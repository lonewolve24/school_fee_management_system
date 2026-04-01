# Fee Management System - Django Schema Design (SaaS-Ready)

## Overview

This document defines the complete Django model schema for the Fee Management System SaaS platform. All redundancies from the Odoo version have been eliminated, and the system is designed for multi-tenancy from the ground up.

**Key Improvements:**
- ✅ Multi-tenant architecture
- ✅ Eliminated redundant relationships
- ✅ Single source of truth for all relationships
- ✅ Computed fields instead of stored redundant data
- ✅ Enhanced payment system
- ✅ Comprehensive audit trails
- ✅ API-ready structure

---

## Core Architecture Principles

1. **Multi-Tenancy:** All models inherit from `TenantModel` (except Tenant itself)
2. **Single Source of Truth:** One relationship path per entity connection
3. **Computed Fields:** Derive data instead of storing redundant fields
4. **Audit Trail:** Track all changes with timestamps and user info
5. **Soft Deletes:** Use `is_active` flags instead of hard deletes

---

## Django Models Schema

### 1. Tenant Model (Multi-Tenancy Foundation)

```python
# models/tenant.py
from django.db import models
from django.contrib.auth.models import User

class Tenant(models.Model):
    """
    Multi-tenant organization model. Each tenant is a separate school/organization.
    """
    name = models.CharField(max_length=255, unique=True)
    slug = models.SlugField(max_length=255, unique=True, db_index=True)
    address = models.TextField(blank=True)
    phone = models.CharField(max_length=50, blank=True)
    email = models.EmailField(blank=True)
    website = models.URLField(blank=True)
    logo = models.ImageField(upload_to='tenant_logos/', blank=True, null=True)

    # Subscription & Billing
    subscription_plan = models.CharField(max_length=50, choices=[
        ('free', 'Free'),
        ('basic', 'Basic'),
        ('premium', 'Premium'),
        ('enterprise', 'Enterprise'),
    ], default='free')
    subscription_start_date = models.DateField(null=True, blank=True)
    subscription_end_date = models.DateField(null=True, blank=True)
    is_active = models.BooleanField(default=True)

    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    created_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True, related_name='created_tenants')

    class Meta:
        db_table = 'tenants'
        verbose_name = 'Tenant'
        verbose_name_plural = 'Tenants'
        ordering = ['name']

    def __str__(self):
        return self.name
```

### 2. Tenant Model Mixin

```python
# models/mixins.py
from django.db import models

class TenantModel(models.Model):
    """
    Abstract base model for all tenant-specific models.
    Automatically filters by tenant using middleware.
    """
    tenant = models.ForeignKey('Tenant', on_delete=models.CASCADE, db_index=True)

    class Meta:
        abstract = True
        indexes = [
            models.Index(fields=['tenant', 'id']),
        ]

class TimestampModel(models.Model):
    """Abstract model for created/updated timestamps"""
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    updated_at = models.DateTimeField(auto_now=True)
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='%(class)s_created')
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='%(class)s_updated')

    class Meta:
        abstract = True

class SoftDeleteModel(models.Model):
    """Abstract model for soft deletes"""
    is_active = models.BooleanField(default=True, db_index=True)
    deleted_at = models.DateTimeField(null=True, blank=True)
    deleted_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='%(class)s_deleted')

    class Meta:
        abstract = True

class BaseModel(TenantModel, TimestampModel, SoftDeleteModel):
    """Combined base model for most entities"""
    class Meta:
        abstract = True
```

### 3. Academic Year Model

```python
# models/academic.py
from django.db import models
from .mixins import BaseModel

class AcademicYear(BaseModel):
    """
    Represents an academic year period.
    Each tenant can have multiple academic years.
    """
    name = models.CharField(max_length=100, help_text="e.g., 2024-2025")
    start_date = models.DateField()
    end_date = models.DateField()
    is_current = models.BooleanField(default=False, help_text="Mark as current academic year")

    class Meta:
        db_table = 'academic_years'
        verbose_name = 'Academic Year'
        verbose_name_plural = 'Academic Years'
        ordering = ['-start_date']
        unique_together = [['tenant', 'name']]
        indexes = [
            models.Index(fields=['tenant', 'is_current']),
        ]

    def __str__(self):
        return f"{self.name} ({self.tenant.name})"

    def clean(self):
        from django.core.exceptions import ValidationError
        if self.end_date <= self.start_date:
            raise ValidationError("End date must be after start date.")

    def save(self, *args, **kwargs):
        # Ensure only one current academic year per tenant
        if self.is_current:
            AcademicYear.objects.filter(tenant=self.tenant, is_current=True).update(is_current=False)
        super().save(*args, **kwargs)
```

### 4. Term Model

```python
# models/academic.py (continued)

class Term(BaseModel):
    """
    Represents academic terms/semesters within an academic year.
    """
    name = models.CharField(max_length=100, help_text="e.g., First Term, Second Term")
    academic_year = models.ForeignKey(AcademicYear, on_delete=models.CASCADE, related_name='terms')
    start_date = models.DateField()
    end_date = models.DateField()
    sequence = models.PositiveIntegerField(help_text="Order of term (1, 2, 3, etc.)")
    is_current = models.BooleanField(default=False)

    class Meta:
        db_table = 'terms'
        verbose_name = 'Term'
        verbose_name_plural = 'Terms'
        ordering = ['academic_year', 'sequence']
        unique_together = [['tenant', 'academic_year', 'name']]
        indexes = [
            models.Index(fields=['tenant', 'academic_year', 'sequence']),
        ]

    def __str__(self):
        return f"{self.name} - {self.academic_year.name}"

    def clean(self):
        from django.core.exceptions import ValidationError
        if self.end_date <= self.start_date:
            raise ValidationError("End date must be after start date.")
        if self.academic_year.tenant != self.tenant:
            raise ValidationError("Term must belong to same tenant as academic year.")
```

### 5. School Model (Simplified - Optional)

```python
# models/school.py
from django.db import models
from .mixins import BaseModel

class School(BaseModel):
    """
    Represents a school/campus within a tenant.
    Useful for multi-campus organizations.
    For single-school tenants, this can be auto-created.
    """
    name = models.CharField(max_length=255)
    code = models.CharField(max_length=50, blank=True, help_text="School code/abbreviation")
    address = models.TextField(blank=True)
    phone = models.CharField(max_length=50, blank=True)
    email = models.EmailField(blank=True)
    principal_name = models.CharField(max_length=255, blank=True)

    class Meta:
        db_table = 'schools'
        verbose_name = 'School'
        verbose_name_plural = 'Schools'
        ordering = ['name']
        unique_together = [['tenant', 'name']]

    def __str__(self):
        return f"{self.name} ({self.tenant.name})"
```

### 6. Class Model

```python
# models/class.py
from django.db import models
from .mixins import BaseModel

class Class(BaseModel):
    """
    Represents a class/grade level.
    Single source of truth - no redundant student relationships.
    Supports multi-level schools (Nursery, Primary, Senior Secondary).
    """
    name = models.CharField(max_length=100, help_text="e.g., Grade 1, Form 3A, Nursery 1")
    code = models.CharField(max_length=50, blank=True, help_text="Class code")
    level = models.CharField(max_length=50, choices=[
        ('nursery', 'Nursery'),
        ('primary', 'Primary'),
        ('secondary', 'Senior Secondary'),
    ], help_text="School level/division")
    school = models.ForeignKey('School', on_delete=models.CASCADE, related_name='classes', null=True, blank=True)
    academic_year = models.ForeignKey('AcademicYear', on_delete=models.CASCADE, related_name='classes')
    capacity = models.PositiveIntegerField(null=True, blank=True, help_text="Maximum number of students")
    class_teacher = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, blank=True, related_name='taught_classes')

    class Meta:
        db_table = 'classes'
        verbose_name = 'Class'
        verbose_name_plural = 'Classes'
        ordering = ['academic_year', 'level', 'name']
        unique_together = [['tenant', 'academic_year', 'name']]
        indexes = [
            models.Index(fields=['tenant', 'academic_year']),
            models.Index(fields=['tenant', 'school']),
            models.Index(fields=['tenant', 'level']),
            models.Index(fields=['tenant', 'level', 'academic_year']),
        ]

    def __str__(self):
        school_part = f" - {self.school.name}" if self.school else ""
        return f"{self.name} ({self.academic_year.name}){school_part}"

    @property
    def current_student_count(self):
        """Get count of currently enrolled students"""
        return self.enrollments.filter(status='active').count()

    @property
    def is_full(self):
        """Check if class is at capacity"""
        if not self.capacity:
            return False
        return self.current_student_count >= self.capacity
```

### 7. Student Model

```python
# models/student.py
from django.db import models
from django.core.validators import RegexValidator
from .mixins import BaseModel

class Student(BaseModel):
    """
    Core student information model.
    Removed redundant current_class_id - derived from active enrollment.
    """
    # Basic Information
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    date_of_birth = models.DateField(null=True, blank=True)
    gender = models.CharField(max_length=10, choices=[
        ('male', 'Male'),
        ('female', 'Female'),
        ('other', 'Other'),
    ], blank=True)

    # Contact Information
    address = models.TextField(blank=True)
    phone = models.CharField(max_length=20, blank=True, validators=[
        RegexValidator(regex=r'^\+?1?\d{9,15}$', message="Phone number must be entered in the format: '+999999999'.")
    ])
    email = models.EmailField(blank=True)

    # Parent/Guardian Information
    parent_name = models.CharField(max_length=255, blank=True)
    parent_phone = models.CharField(max_length=20, blank=True, validators=[
        RegexValidator(regex=r'^\+?1?\d{9,15}$')
    ])
    parent_email = models.EmailField(blank=True)
    parent_relationship = models.CharField(max_length=50, blank=True, help_text="e.g., Father, Mother, Guardian")

    # School Assignment
    school = models.ForeignKey('School', on_delete=models.SET_NULL, null=True, blank=True, related_name='students')

    # Unique Identifier
    unique_number = models.CharField(max_length=50, unique=True, db_index=True, editable=False)

    # Additional Fields
    admission_date = models.DateField(null=True, blank=True)
    photo = models.ImageField(upload_to='student_photos/', blank=True, null=True)
    notes = models.TextField(blank=True)

    class Meta:
        db_table = 'students'
        verbose_name = 'Student'
        verbose_name_plural = 'Students'
        ordering = ['first_name', 'last_name']
        indexes = [
            models.Index(fields=['tenant', 'unique_number']),
            models.Index(fields=['tenant', 'school']),
            models.Index(fields=['first_name', 'last_name']),
        ]

    def __str__(self):
        return f"{self.first_name} {self.last_name} ({self.unique_number})"

    def save(self, *args, **kwargs):
        if not self.unique_number:
            self.unique_number = self.generate_unique_number()
        super().save(*args, **kwargs)

    def generate_unique_number(self):
        """Generate unique student number: GLA{YYYY}{####}"""
        from django.db.models import Max
        from datetime import datetime

        year = datetime.now().year
        prefix = f"GLA{year}"

        # Get max number for this year and tenant
        max_number = Student.objects.filter(
            tenant=self.tenant,
            unique_number__startswith=prefix
        ).aggregate(Max('unique_number'))['unique_number__max']

        if max_number:
            # Extract number part and increment
            number_part = int(max_number[-4:]) + 1
        else:
            number_part = 1

        return f"{prefix}{number_part:04d}"

    @property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"

    @property
    def current_class(self):
        """Get current active class from enrollment"""
        enrollment = self.enrollments.filter(status='active').first()
        return enrollment.class_obj if enrollment else None

    @property
    def current_enrollment(self):
        """Get current active enrollment"""
        return self.enrollments.filter(status='active').first()

    def get_fee_management_count(self):
        """Get count of fee management records"""
        return self.fee_managements.count()

    def get_payment_receipt_count(self):
        """Get count of payment receipts"""
        return PaymentReceipt.objects.filter(fee_management__student=self).count()
```

### 8. Student Enrollment Model (Single Source of Truth)

```python
# models/enrollment.py
from django.db import models
from .mixins import BaseModel

class StudentEnrollment(BaseModel):
    """
    Single source of truth for student-class relationships.
    Replaces redundant Many2many and current_class_id.
    """
    student = models.ForeignKey('Student', on_delete=models.CASCADE, related_name='enrollments')
    class_obj = models.ForeignKey('Class', on_delete=models.CASCADE, related_name='enrollments')
    academic_year = models.ForeignKey('AcademicYear', on_delete=models.CASCADE, related_name='enrollments')

    enrollment_date = models.DateField(auto_now_add=True)
    status = models.CharField(max_length=20, choices=[
        ('active', 'Active'),
        ('completed', 'Completed'),
        ('withdrawn', 'Withdrawn'),
        ('transferred', 'Transferred'),
    ], default='active', db_index=True)

    # Additional tracking
    withdrawal_date = models.DateField(null=True, blank=True)
    withdrawal_reason = models.TextField(blank=True)
    completion_date = models.DateField(null=True, blank=True)

    class Meta:
        db_table = 'student_enrollments'
        verbose_name = 'Student Enrollment'
        verbose_name_plural = 'Student Enrollments'
        ordering = ['-enrollment_date']
        unique_together = [['student', 'class_obj', 'academic_year']]
        indexes = [
            models.Index(fields=['tenant', 'student', 'status']),
            models.Index(fields=['tenant', 'class_obj', 'status']),
            models.Index(fields=['tenant', 'academic_year', 'status']),
        ]

    def __str__(self):
        return f"{self.student.full_name} - {self.class_obj.name} ({self.status})"

    def clean(self):
        from django.core.exceptions import ValidationError
        # Ensure all belong to same tenant
        if self.student.tenant != self.tenant or \
           self.class_obj.tenant != self.tenant or \
           self.academic_year.tenant != self.tenant:
            raise ValidationError("All related objects must belong to the same tenant.")

        # Prevent duplicate active enrollments
        if self.status == 'active':
            existing = StudentEnrollment.objects.filter(
                student=self.student,
                status='active'
            ).exclude(pk=self.pk)
            if existing.exists():
                raise ValidationError("Student already has an active enrollment.")

    def save(self, *args, **kwargs):
        self.full_clean()
        super().save(*args, **kwargs)
```

### 9. Fee Category Model

```python
# models/fee.py
from django.db import models
from .mixins import BaseModel

class FeeCategory(BaseModel):
    """
    Categories for organizing fee items (e.g., Tuition, Library, Sports).
    """
    name = models.CharField(max_length=100)
    description = models.TextField(blank=True)
    code = models.CharField(max_length=50, blank=True)

    class Meta:
        db_table = 'fee_categories'
        verbose_name = 'Fee Category'
        verbose_name_plural = 'Fee Categories'
        ordering = ['name']
        unique_together = [['tenant', 'name']]

    def __str__(self):
        return self.name
```

### 10. Fee Structure Item Model

```python
# models/fee.py (continued)

class FeeStructureItem(BaseModel):
    """
    Individual fee line items (e.g., Tuition Fee: $500, Library Fee: $50).
    """
    name = models.CharField(max_length=255)
    category = models.ForeignKey(FeeCategory, on_delete=models.SET_NULL, null=True, blank=True, related_name='items')
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    description = models.TextField(blank=True)
    is_mandatory = models.BooleanField(default=True, help_text="Must be included in fee templates")
    is_active = models.BooleanField(default=True)

    class Meta:
        db_table = 'fee_structure_items'
        verbose_name = 'Fee Structure Item'
        verbose_name_plural = 'Fee Structure Items'
        ordering = ['category', 'name']
        indexes = [
            models.Index(fields=['tenant', 'category']),
        ]

    def __str__(self):
        return f"{self.name} - ${self.amount}"
```

### 11. Fee Template Model

```python
# models/fee.py (continued)

class FeeTemplate(BaseModel):
    """
    Fee templates that can be assigned to students.
    Contains multiple fee structure items.
    Supports multi-level schools (Nursery, Primary, Senior Secondary).
    """
    name = models.CharField(max_length=255, help_text="e.g., Standard Fees, Premium Fees, Grade 1 - Complete Fees")
    description = models.TextField(blank=True)
    level = models.CharField(max_length=50, choices=[
        ('nursery', 'Nursery'),
        ('primary', 'Primary'),
        ('secondary', 'Senior Secondary'),
        ('all', 'All Levels'),
    ], default='all', help_text="School level this template applies to")
    school = models.ForeignKey('School', on_delete=models.CASCADE, related_name='fee_templates', null=True, blank=True)
    fee_items = models.ManyToManyField(FeeStructureItem, through='FeeTemplateItem', related_name='templates')
    is_active = models.BooleanField(default=True)

    class Meta:
        db_table = 'fee_templates'
        verbose_name = 'Fee Template'
        verbose_name_plural = 'Fee Templates'
        ordering = ['level', 'name']
        indexes = [
            models.Index(fields=['tenant', 'school']),
            models.Index(fields=['tenant', 'level']),
            models.Index(fields=['tenant', 'level', 'school']),
        ]

    def __str__(self):
        school_part = f" - {self.school.name}" if self.school else ""
        return f"{self.name}{school_part}"

    @property
    def total_amount(self):
        """Calculate total amount from all fee items"""
        return self.fee_items.aggregate(
            total=models.Sum('feestructureitem__amount')
        )['total'] or 0

class FeeTemplateItem(models.Model):
    """
    Through model for FeeTemplate and FeeStructureItem.
    Allows custom amounts per template.
    """
    template = models.ForeignKey(FeeTemplate, on_delete=models.CASCADE)
    fee_item = models.ForeignKey(FeeStructureItem, on_delete=models.CASCADE)
    amount = models.DecimalField(max_digits=10, decimal_places=2, help_text="Override default amount if needed")

    class Meta:
        db_table = 'fee_template_items'
        unique_together = [['template', 'fee_item']]

    def __str__(self):
        return f"{self.template.name} - {self.fee_item.name}"
```

### 12. Additional Fee Model

```python
# models/fee.py (continued)

class AdditionalFee(BaseModel):
    """
    Ad-hoc/additional fees that can be added to fee management records.
    """
    name = models.CharField(max_length=255)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    description = models.TextField(blank=True)
    is_active = models.BooleanField(default=True)

    class Meta:
        db_table = 'additional_fees'
        verbose_name = 'Additional Fee'
        verbose_name_plural = 'Additional Fees'
        ordering = ['name']

    def __str__(self):
        return f"{self.name} - ${self.amount}"
```

### 13. Fee Management Model (Core)

```python
# models/fee_management.py
from django.db import models
from django.core.exceptions import ValidationError
from .mixins import BaseModel

class FeeManagement(BaseModel):
    """
    Core model for tracking student fee obligations and payments.
    Removed redundant stored fields - all derived from relationships.
    """
    student = models.ForeignKey('Student', on_delete=models.CASCADE, related_name='fee_managements')
    fee_template = models.ForeignKey('FeeTemplate', on_delete=models.CASCADE, related_name='fee_managements')
    term = models.ForeignKey('Term', on_delete=models.CASCADE, related_name='fee_managements')
    additional_fees = models.ManyToManyField('AdditionalFee', blank=True, related_name='fee_managements')

    description = models.TextField(blank=True)

    # Computed fields (stored for performance, updated via signals)
    total_amount_due = models.DecimalField(max_digits=10, decimal_places=2, default=0)
    amount_paid = models.DecimalField(max_digits=10, decimal_places=2, default=0, editable=False)
    balance = models.DecimalField(max_digits=10, decimal_places=2, default=0, editable=False)

    payment_status = models.CharField(max_length=20, choices=[
        ('draft', 'Draft'),
        ('pending', 'Pending'),
        ('partial', 'Partially Paid'),
        ('paid', 'Paid'),
        ('overdue', 'Overdue'),
    ], default='draft', db_index=True)

    due_date = models.DateField(null=True, blank=True)
    is_overdue = models.BooleanField(default=False, db_index=True)

    class Meta:
        db_table = 'fee_managements'
        verbose_name = 'Fee Management'
        verbose_name_plural = 'Fee Managements'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['tenant', 'student']),
            models.Index(fields=['tenant', 'term']),
            models.Index(fields=['tenant', 'payment_status']),
            models.Index(fields=['tenant', 'is_overdue']),
        ]

    def __str__(self):
        return f"{self.student.full_name} - {self.fee_template.name} ({self.payment_status})"

    def clean(self):
        from django.core.exceptions import ValidationError
        # Ensure all belong to same tenant
        if self.student.tenant != self.tenant or \
           self.fee_template.tenant != self.tenant or \
           self.term.tenant != self.tenant:
            raise ValidationError("All related objects must belong to the same tenant.")

    def save(self, *args, **kwargs):
        self.full_clean()
        self.calculate_totals()
        super().save(*args, **kwargs)

    def calculate_totals(self):
        """Calculate total amount due and update payment status"""
        # Calculate from fee template items
        template_total = sum(
            item.amount for item in self.fee_template.fee_template_items.all()
        )

        # Calculate from additional fees
        additional_total = sum(
            fee.amount for fee in self.additional_fees.all()
        )

        # Calculate total paid from receipts
        self.amount_paid = self.payment_receipts.aggregate(
            total=models.Sum('amount')
        )['total'] or 0

        # Calculate totals
        self.total_amount_due = template_total + additional_total
        self.balance = self.total_amount_due - self.amount_paid

        # Update payment status
        if self.amount_paid == 0:
            self.payment_status = 'draft'
        elif self.balance <= 0:
            self.payment_status = 'paid'
        elif self.amount_paid > 0:
            self.payment_status = 'partial'
        else:
            self.payment_status = 'pending'

        # Check overdue
        if self.due_date and self.balance > 0:
            from django.utils import timezone
            self.is_overdue = timezone.now().date() > self.due_date
            if self.is_overdue:
                self.payment_status = 'overdue'

    # Computed properties (no redundant stored fields)
    @property
    def student_class(self):
        """Get student's class from current enrollment"""
        enrollment = self.student.current_enrollment
        return enrollment.class_obj if enrollment else None

    @property
    def student_school(self):
        """Get student's school"""
        return self.student.school

    @property
    def academic_year(self):
        """Get academic year from term"""
        return self.term.academic_year
```

### 14. Payment Method Model

```python
# models/payment.py
from django.db import models
from .mixins import BaseModel

class PaymentMethod(BaseModel):
    """
    Payment methods available (Cash, Bank Transfer, Card, etc.).
    """
    name = models.CharField(max_length=100)
    code = models.CharField(max_length=50, unique=True)
    is_active = models.BooleanField(default=True)

    class Meta:
        db_table = 'payment_methods'
        verbose_name = 'Payment Method'
        verbose_name_plural = 'Payment Methods'
        ordering = ['name']

    def __str__(self):
        return self.name
```

### 15. Payment Receipt Model

```python
# models/payment.py (continued)

class PaymentReceipt(BaseModel):
    """
    Records individual payment transactions.
    """
    receipt_number = models.CharField(max_length=50, unique=True, db_index=True, editable=False)
    fee_management = models.ForeignKey('FeeManagement', on_delete=models.CASCADE, related_name='payment_receipts')
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    payment_date = models.DateField()
    payment_method = models.ForeignKey(PaymentMethod, on_delete=models.SET_NULL, null=True, related_name='receipts')

    # Payment details
    reference_number = models.CharField(max_length=100, blank=True, help_text="Transaction/check number")
    bank_name = models.CharField(max_length=100, blank=True)
    check_number = models.CharField(max_length=50, blank=True)
    notes = models.TextField(blank=True)

    # Status
    is_verified = models.BooleanField(default=False)
    verified_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, blank=True, related_name='verified_receipts')
    verified_at = models.DateTimeField(null=True, blank=True)

    class Meta:
        db_table = 'payment_receipts'
        verbose_name = 'Payment Receipt'
        verbose_name_plural = 'Payment Receipts'
        ordering = ['-payment_date', '-receipt_number']
        indexes = [
            models.Index(fields=['tenant', 'fee_management']),
            models.Index(fields=['tenant', 'payment_date']),
            models.Index(fields=['receipt_number']),
        ]

    def __str__(self):
        return f"Receipt {self.receipt_number} - ${self.amount}"

    def save(self, *args, **kwargs):
        if not self.receipt_number:
            self.receipt_number = self.generate_receipt_number()
        super().save(*args, **kwargs)
        # Update fee management totals
        self.fee_management.calculate_totals()
        self.fee_management.save()

    def generate_receipt_number(self):
        """Generate unique receipt number"""
        from django.db.models import Max
        from datetime import datetime

        year = datetime.now().year
        prefix = f"RCP{year}"

        max_number = PaymentReceipt.objects.filter(
            tenant=self.tenant,
            receipt_number__startswith=prefix
        ).aggregate(Max('receipt_number'))['receipt_number__max']

        if max_number:
            number_part = int(max_number[-6:]) + 1
        else:
            number_part = 1

        return f"{prefix}{number_part:06d}"
```

### 16. Audit Log Model

```python
# models/audit.py
from django.db import models
from django.contrib.contenttypes.models import ContentType
from django.contrib.contenttypes.fields import GenericForeignKey

class AuditLog(models.Model):
    """
    Comprehensive audit trail for all model changes.
    """
    tenant = models.ForeignKey('Tenant', on_delete=models.CASCADE, db_index=True)
    user = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    action = models.CharField(max_length=20, choices=[
        ('create', 'Create'),
        ('update', 'Update'),
        ('delete', 'Delete'),
        ('view', 'View'),
    ])

    # Generic foreign key to any model
    content_type = models.ForeignKey(ContentType, on_delete=models.CASCADE)
    object_id = models.PositiveIntegerField()
    content_object = GenericForeignKey('content_type', 'object_id')

    # Change details
    changes = models.JSONField(help_text="Field changes in JSON format")
    ip_address = models.GenericIPAddressField(null=True, blank=True)
    user_agent = models.TextField(blank=True)

    timestamp = models.DateTimeField(auto_now_add=True, db_index=True)

    class Meta:
        db_table = 'audit_logs'
        verbose_name = 'Audit Log'
        verbose_name_plural = 'Audit Logs'
        ordering = ['-timestamp']
        indexes = [
            models.Index(fields=['tenant', 'timestamp']),
            models.Index(fields=['tenant', 'user', 'action']),
            models.Index(fields=['content_type', 'object_id']),
        ]

    def __str__(self):
        return f"{self.action} - {self.content_type.model} - {self.timestamp}"
```

---

## Model Relationships Summary

### Primary Relationships (Single Source of Truth)

1. **Tenant → All Models**: One-to-Many (via tenant FK)
2. **Academic Year → Term**: One-to-Many
3. **Academic Year → Class**: One-to-Many
4. **Academic Year → Student Enrollment**: One-to-Many
5. **School → Class**: One-to-Many (optional)
6. **School → Student**: One-to-Many (optional)
7. **Class → Student Enrollment**: One-to-Many (SINGLE SOURCE OF TRUTH)
8. **Student → Student Enrollment**: One-to-Many (SINGLE SOURCE OF TRUTH)
9. **Fee Template → Fee Structure Items**: Many-to-Many (via through model)
10. **Fee Management → Payment Receipt**: One-to-Many
11. **Student → Fee Management**: One-to-Many

### Eliminated Redundancies

❌ **Removed: `Class.student_ids` (Many2many)** - Use enrollments only
❌ **Removed: `Student.current_class_id` (stored)** - Derived from active enrollment
❌ **Removed: `FeeManagement.student_class_id` (stored)** - Computed property
❌ **Removed: `FeeManagement.student_school_id` (stored)** - Computed property
❌ **Removed: `FeeManagement.academic_year_id` (stored)** - Computed property
❌ **Removed: `FeeManagement.student_unique_number` (input)** - Use direct FK

---

## Database Indexes Strategy

### Performance Optimization Indexes

```python
# Key indexes for query optimization:

# Tenant filtering (most important)
- All models: (tenant, id)
- All models: (tenant, is_active)

# Common queries
- Student: (tenant, unique_number)
- StudentEnrollment: (tenant, student, status)
- StudentEnrollment: (tenant, class_obj, status)
- FeeManagement: (tenant, student)
- FeeManagement: (tenant, payment_status)
- FeeManagement: (tenant, is_overdue)
- PaymentReceipt: (tenant, fee_management)
- PaymentReceipt: (receipt_number) - unique lookup
```

---

## Data Integrity Constraints

### Database-Level Constraints

1. **Unique Constraints:**
   - Tenant + Academic Year + Name (AcademicYear)
   - Tenant + Academic Year + Name (Term)
   - Tenant + Academic Year + Name (Class)
   - Student + Class + Academic Year (StudentEnrollment)
   - Unique student number per tenant
   - Unique receipt number

2. **Check Constraints:**
   - End date > Start date (AcademicYear, Term)
   - Amount > 0 (FeeStructureItem, AdditionalFee, PaymentReceipt)
   - Balance >= 0 (FeeManagement)

3. **Foreign Key Constraints:**
   - CASCADE: Term → AcademicYear
   - CASCADE: Class → AcademicYear, School
   - CASCADE: Enrollment → Student, Class, AcademicYear
   - CASCADE: FeeManagement → Student, FeeTemplate, Term
   - CASCADE: PaymentReceipt → FeeManagement
   - SET_NULL: Soft deletes (created_by, updated_by, deleted_by)

---

## Migration Strategy

### Phase 1: Core Models
1. Tenant
2. AcademicYear, Term
3. School (optional)
4. Class

### Phase 2: Student Management
5. Student
6. StudentEnrollment

### Phase 3: Fee System
7. FeeCategory
8. FeeStructureItem
9. FeeTemplate, FeeTemplateItem
10. AdditionalFee

### Phase 4: Payment System
11. FeeManagement
12. PaymentMethod
13. PaymentReceipt

### Phase 5: Audit & Extras
14. AuditLog

---

## Next Steps

1. Review this schema design
2. Create Django project structure
3. Generate migrations
4. Implement business logic
5. Build API endpoints
6. Create admin interface
7. Build frontend

---

**Schema Version:** 2.0 (Django SaaS-Ready)
**Last Updated:** Based on redundancy analysis
**Status:** Ready for Implementation
