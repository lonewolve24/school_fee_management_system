# Real-World Fee Structure (African Schools Context)

## Understanding the Actual Fee Structure

### Key Principles:
1. **Same Tuition Per Level:** All students in the same level (e.g., all Nursery students) pay the SAME tuition
2. **Term-Based Variations:** Each term can have different total amounts due to one-time items
3. **Shared Templates:** All classes in a level can share the same fee template per term

---

## Fee Structure Reality

### Example: Nursery School

**All Nursery students pay the same, but terms differ:**

```python
# Term 1 - Includes one-time items
{
    "term": "First Term 2024-2025",
    "level": "Nursery",
    "fee_template": "Nursery - Term 1 Fees",
    "fee_items": [
        {
            "name": "Tuition Fee - Nursery",
            "amount": 300.00,  # Same for all Nursery students
            "category": "Tuition Fees"
        },
        {
            "name": "Library Fee - Nursery",
            "amount": 50.00,
            "category": "Library Fees"
        },
        {
            "name": "Sports Fee - Nursery",
            "amount": 30.00,
            "category": "Sports Fees"
        },
        {
            "name": "Development Fee - Nursery",
            "amount": 100.00,
            "category": "Development Fees"
        },
        # Term 1 Specific Items (one-time purchases)
        {
            "name": "Uniform Fee",
            "amount": 150.00,
            "category": "Additional Fees",
            "term_specific": True  # Only in Term 1
        },
        {
            "name": "Textbook Fee",
            "amount": 200.00,
            "category": "Additional Fees",
            "term_specific": True  # Only in Term 1
        }
    ],
    "total_amount": 880.00  # Term 1 total
}

# Term 2 - No one-time items
{
    "term": "Second Term 2024-2025",
    "level": "Nursery",
    "fee_template": "Nursery - Term 2 Fees",
    "fee_items": [
        {
            "name": "Tuition Fee - Nursery",
            "amount": 300.00,  # Same tuition
            "category": "Tuition Fees"
        },
        {
            "name": "Library Fee - Nursery",
            "amount": 50.00,
            "category": "Library Fees"
        },
        {
            "name": "Sports Fee - Nursery",
            "amount": 30.00,
            "category": "Sports Fees"
        },
        {
            "name": "Development Fee - Nursery",
            "amount": 100.00,
            "category": "Development Fees"
        }
        # No uniform/textbook fees (already paid in Term 1)
    ],
    "total_amount": 480.00  # Term 2 total (lower)
}

# Term 3 - Same as Term 2
{
    "term": "Third Term 2024-2025",
    "level": "Nursery",
    "fee_template": "Nursery - Term 3 Fees",
    "fee_items": [
        # Same items as Term 2
    ],
    "total_amount": 480.00  # Term 3 total (same as Term 2)
}
```

---

### Example: Primary School

**All Primary classes share the same template per term:**

```python
# Term 1 - All Primary Classes (Grade 1-6)
{
    "term": "First Term 2024-2025",
    "level": "Primary",
    "fee_template": "Primary - Term 1 Fees",  # Shared by all grades
    "applies_to": ["Grade 1", "Grade 2", "Grade 3", "Grade 4", "Grade 5", "Grade 6"],
    "fee_items": [
        {
            "name": "Tuition Fee - Primary",
            "amount": 600.00,  # Same for all Primary students
            "category": "Tuition Fees"
        },
        {
            "name": "Library Fee - Primary",
            "amount": 75.00,
            "category": "Library Fees"
        },
        {
            "name": "Sports Fee - Primary",
            "amount": 50.00,
            "category": "Sports Fees"
        },
        {
            "name": "ICT Fee - Primary",
            "amount": 100.00,
            "category": "ICT Fees"
        },
        {
            "name": "Development Fee - Primary",
            "amount": 150.00,
            "category": "Development Fees"
        },
        {
            "name": "Examination Fee - Primary",
            "amount": 50.00,
            "category": "Examination Fees"
        },
        # Term 1 Specific
        {
            "name": "Uniform Fee",
            "amount": 200.00,
            "category": "Additional Fees",
            "term_specific": True
        },
        {
            "name": "Textbook Fee",
            "amount": 250.00,
            "category": "Additional Fees",
            "term_specific": True
        }
    ],
    "total_amount": 1475.00  # Term 1 total
}

# Term 2 - All Primary Classes (same template, no one-time items)
{
    "term": "Second Term 2024-2025",
    "level": "Primary",
    "fee_template": "Primary - Term 2 Fees",
    "applies_to": ["Grade 1", "Grade 2", "Grade 3", "Grade 4", "Grade 5", "Grade 6"],
    "fee_items": [
        # Same recurring fees, NO uniform/textbook
    ],
    "total_amount": 1025.00  # Term 2 total (lower)
}

# Term 3 - Same as Term 2
{
    "term": "Third Term 2024-2025",
    "level": "Primary",
    "fee_template": "Primary - Term 3 Fees",
    "total_amount": 1025.00  # Same as Term 2
}
```

---

### Example: Senior Secondary School

```python
# Term 1 - All Secondary Classes
{
    "term": "First Term 2024-2025",
    "level": "Senior Secondary",
    "fee_template": "Secondary - Term 1 Fees",
    "applies_to": ["Form 1", "Form 2", "Form 3", "Form 4", "Form 5", "Form 6"],
    "fee_items": [
        {
            "name": "Tuition Fee - Secondary",
            "amount": 1200.00,  # Same for all Secondary students
            "category": "Tuition Fees"
        },
        {
            "name": "Library Fee - Secondary",
            "amount": 100.00,
            "category": "Library Fees"
        },
        {
            "name": "Sports Fee - Secondary",
            "amount": 75.00,
            "category": "Sports Fees"
        },
        {
            "name": "Laboratory Fee - Science",
            "amount": 200.00,
            "category": "Laboratory Fees"
        },
        {
            "name": "ICT Fee - Secondary",
            "amount": 150.00,
            "category": "ICT Fees"
        },
        {
            "name": "Development Fee - Secondary",
            "amount": 200.00,
            "category": "Development Fees"
        },
        {
            "name": "Examination Fee - Secondary",
            "amount": 100.00,
            "category": "Examination Fees"
        },
        {
            "name": "Medical Fee - Secondary",
            "amount": 50.00,
            "category": "Medical Fees"
        },
        # Term 1 Specific
        {
            "name": "Uniform Fee",
            "amount": 300.00,
            "category": "Additional Fees",
            "term_specific": True
        },
        {
            "name": "Textbook Fee",
            "amount": 400.00,
            "category": "Additional Fees",
            "term_specific": True
        }
    ],
    "total_amount": 2775.00  # Term 1 total
}

# Term 2 & 3 - Same (no one-time items)
{
    "term": "Second Term 2024-2025",
    "level": "Senior Secondary",
    "fee_template": "Secondary - Term 2 Fees",
    "total_amount": 2075.00  # Lower (no uniform/textbook)
}
```

---

## Updated Schema Design

### Fee Template with Term Support

```python
class FeeTemplate(BaseModel):
    """
    Fee templates that can be assigned to students.
    Supports term-specific variations (Term 1 has more items than Term 2/3).
    """
    name = models.CharField(max_length=255, help_text="e.g., Nursery - Term 1 Fees")
    description = models.TextField(blank=True)
    level = models.CharField(max_length=50, choices=[
        ('nursery', 'Nursery'),
        ('primary', 'Primary'),
        ('secondary', 'Senior Secondary'),
    ])
    term = models.ForeignKey('Term', on_delete=models.CASCADE, related_name='fee_templates', null=True, blank=True,
                              help_text="If set, template is specific to this term. If null, applies to all terms.")
    school = models.ForeignKey('School', on_delete=models.CASCADE, related_name='fee_templates', null=True, blank=True)
    fee_items = models.ManyToManyField(FeeStructureItem, through='FeeTemplateItem', related_name='templates')
    is_active = models.BooleanField(default=True)
    is_term_specific = models.BooleanField(default=False, help_text="True if this template has term-specific items")

    class Meta:
        db_table = 'fee_templates'
        verbose_name = 'Fee Template'
        verbose_name_plural = 'Fee Templates'
        ordering = ['level', 'term', 'name']
        indexes = [
            models.Index(fields=['tenant', 'level', 'term']),
        ]

    def __str__(self):
        term_part = f" - {self.term.name}" if self.term else ""
        return f"{self.name}{term_part}"
```

### Fee Structure Item with Term Flag

```python
class FeeStructureItem(BaseModel):
    """
    Individual fee line items.
    Can be marked as term-specific (only appears in Term 1).
    """
    name = models.CharField(max_length=255)
    category = models.ForeignKey(FeeCategory, on_delete=models.SET_NULL, null=True, blank=True, related_name='items')
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    description = models.TextField(blank=True)
    is_mandatory = models.BooleanField(default=True)
    is_term_specific = models.BooleanField(default=False,
                                          help_text="True if this item only appears in Term 1 (e.g., Uniform, Textbook)")
    is_active = models.BooleanField(default=True)

    class Meta:
        db_table = 'fee_structure_items'
        verbose_name = 'Fee Structure Item'
        verbose_name_plural = 'Fee Structure Items'
        ordering = ['category', 'name']
```

---

## Simplified Fee Setup Process

### Step 1: Create Base Fee Items (One Time)

```python
# Create recurring fees (used in all terms)
recurring_fees = [
    {"name": "Tuition Fee - Nursery", "amount": 300.00, "is_term_specific": False},
    {"name": "Tuition Fee - Primary", "amount": 600.00, "is_term_specific": False},
    {"name": "Tuition Fee - Secondary", "amount": 1200.00, "is_term_specific": False},
    {"name": "Library Fee - Nursery", "amount": 50.00, "is_term_specific": False},
    # ... etc
]

# Create term-specific fees (only Term 1)
term1_fees = [
    {"name": "Uniform Fee - Nursery", "amount": 150.00, "is_term_specific": True},
    {"name": "Uniform Fee - Primary", "amount": 200.00, "is_term_specific": True},
    {"name": "Textbook Fee - Nursery", "amount": 200.00, "is_term_specific": True},
    {"name": "Textbook Fee - Primary", "amount": 250.00, "is_term_specific": True},
    # ... etc
]
```

### Step 2: Create Templates Per Term

```python
# Term 1 Templates (include term-specific items)
nursery_term1 = FeeTemplate.objects.create(
    name="Nursery - Term 1 Fees",
    level="nursery",
    term=term1,
    is_term_specific=True
)
# Add all recurring fees + term-specific fees

# Term 2 Templates (only recurring fees)
nursery_term2 = FeeTemplate.objects.create(
    name="Nursery - Term 2 Fees",
    level="nursery",
    term=term2,
    is_term_specific=False
)
# Add only recurring fees (no uniform/textbook)

# Term 3 Templates (same as Term 2)
nursery_term3 = FeeTemplate.objects.create(
    name="Nursery - Term 3 Fees",
    level="nursery",
    term=term3,
    is_term_specific=False
)
# Same as Term 2
```

### Step 3: Auto-Assign to Students

```python
# When student enrolls in Nursery class
def auto_assign_fees_on_enrollment(student, class_obj, term):
    # Get template for student's level and term
    template = FeeTemplate.objects.get(
        level=class_obj.level,
        term=term,
        is_active=True
    )

    # Create fee management record
    FeeManagement.objects.create(
        student=student,
        fee_template=template,
        term=term
    )

    # Auto-generate notification message
    generate_fee_notification(student, template, term)
```

---

## Summary Table: Fee Structure by Level and Term

| Level | Term | Tuition | Other Recurring Fees | Term 1 Specific | Total Term 1 | Total Term 2/3 |
|-------|------|---------|----------------------|-----------------|---------------|----------------|
| Nursery | Term 1 | $300 | $180 | Uniform $150, Textbook $200 | **$880** | - |
| Nursery | Term 2/3 | $300 | $180 | None | - | **$480** |
| Primary | Term 1 | $600 | $425 | Uniform $200, Textbook $250 | **$1,475** | - |
| Primary | Term 2/3 | $600 | $425 | None | - | **$1,025** |
| Secondary | Term 1 | $1,200 | $875 | Uniform $300, Textbook $400 | **$2,775** | - |
| Secondary | Term 2/3 | $1,200 | $875 | None | - | **$2,075** |

---

## Key Points

1. **Same Tuition Per Level:** All students in Nursery pay $300, all Primary pay $600, all Secondary pay $1,200
2. **Term Variations:** Term 1 is higher due to one-time items (uniform, textbook)
3. **Term 2 = Term 3:** Same amount (no new one-time items)
4. **Shared Templates:** All classes in a level share the same template per term
5. **Auto-Assignment:** System automatically assigns correct template when student enrolls

---

**This structure reflects the actual African school fee system!**
