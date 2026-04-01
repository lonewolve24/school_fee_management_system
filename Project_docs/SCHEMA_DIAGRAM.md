# Fee Management System - Visual Schema Diagram

## Entity Relationship Diagram (ERD)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ACADEMIC YEAR                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │ name (Char, Required)                                               │  │
│  │ start_date (Date, Required)                                         │  │
│  │ end_date (Date, Optional)                                           │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
           │                              │                              │
           │ 1                            │ 1                            │ 1
           │                              │                              │
           │                              │                              │
           ▼ M                            ▼ M                            ▼ M
┌──────────────────────┐    ┌──────────────────────┐    ┌──────────────────────┐
│        TERM          │    │        CLASS         │    │  STUDENT ENROLLMENT  │
│ ┌──────────────────┐ │    │ ┌──────────────────┐ │    │ ┌──────────────────┐ │
│ │ name (Char)      │ │    │ │ class_name       │ │    │ │ name (Computed)  │ │
│ │ start_date       │ │    │ │ school_id (M2O)  │ │    │ │ student_id (M2O) │ │
│ │ end_date         │ │    │ │ academic_year_id │ │    │ │ class_id (M2O)   │ │
│ │ academic_year_id│ │    │ │ student_ids (M2M)│ │    │ │ academic_year_id│ │
│ └──────────────────┘ │    │ │ enrollment_ids   │ │    │ │ enrollment_date  │ │
└──────────────────────┘    │ └──────────────────┘ │    │ │ status (Selection│ │
                            └──────────────────────┘     │ └──────────────────┘ │
                                    │                    └──────────────────────┘
                                    │                              │
                                    │ M                            │ M
                                    │                              │
                                    │                              │
                                    ▼                              ▼
                            ┌──────────────────────┐    ┌──────────────────────┐
                            │      STUDENT          │    │   FEES MANAGEMENT    │
                            │ ┌──────────────────┐ │    │ ┌──────────────────┐ │
                            │ │ first_name       │ │    │ │ student_unique_no │ │
                            │ │ last_name        │ │    │ │ student_id (M2O) │ │
                            │ │ date_of_birth    │ │    │ │ fees_id (M2O)    │ │
                            │ │ address          │ │    │ │ term_id (M2O)    │ │
                            │ │ parent           │ │    │ │ other_fees (M2M) │ │
                            │ │ unique_number    │ │    │ │ total_amount_due │ │
                            │ │ parent_phone     │ │    │ │ amount_paid      │ │
                            │ │ school_id (M2O)  │ │    │ │ payment_status   │ │
                            │ │ current_class_id │ │    │ │ payment_receipts │ │
                            │ └──────────────────┘ │    │ │ student_class_id │ │
                            └──────────────────────┘     │ │ student_school_id│ │
                                    │                    │ │ academic_year_id │ │
                                    │ M                  │ └──────────────────┘ │
                                    │                    └──────────────────────┘
                                    │                              │
                                    │                              │ 1
                                    │                              │
                                    │                              ▼ M
                                    │                    ┌──────────────────────┐
                                    │                    │   PAYMENT RECEIPT    │
                                    │                    │ ┌──────────────────┐ │
                                    │                    │ │ fees_management  │ │
                                    │                    │ │ amount           │ │
                                    │                    │ │ payment_date     │ │
                                    │                    │ │ receipt_number   │ │
                                    │                    │ │ payment_method   │ │
                                    │                    │ └──────────────────┘ │
                                    │                    └──────────────────────┘
                                    │
                                    │ M
                                    │
                                    ▼
                            ┌──────────────────────┐
                            │        SCHOOL         │
                            │ ┌──────────────────┐ │
                            │ │ name (Char)      │ │
                            │ │ address          │ │
                            │ │ phone            │ │
                            │ └──────────────────┘ │
                            └──────────────────────┘
                                    │
                                    │ 1
                                    │
                                    ▼ M
                            ┌──────────────────────┐
                            │        FEES           │
                            │ ┌──────────────────┐ │
                            │ │ fee_name         │ │
                            │ │ fees_structure   │ │
                            │ │ school_id (M2O)  │ │
                            │ └──────────────────┘ │
                            └──────────────────────┘
                                    │
                                    │ M
                                    │
                                    ▼ M
                            ┌──────────────────────┐
                            │   FEES STRUCTURE     │
                            │ ┌──────────────────┐ │
                            │ │ name (Char)      │ │
                            │ │ amount (Float)  │ │
                            │ │ category         │ │
                            │ └──────────────────┘ │
                            └──────────────────────┘

                            ┌──────────────────────┐
                            │     FEES OTHER        │
                            │ ┌──────────────────┐ │
                            │ │ name (Char)     │ │
                            │ │ amount (Float)  │ │
                            │ └──────────────────┘ │
                            └──────────────────────┘
                                    │
                                    │ M
                                    │
                                    ▼ M
                            ┌──────────────────────┐
                            │   FEES MANAGEMENT    │
                            │ (other_fees field)   │
                            └──────────────────────┘
```

## Relationship Summary Table

| Parent Model | Relationship Type | Child Model | Field Name | Notes |
|--------------|------------------|-------------|------------|-------|
| Academic Year | One-to-Many | Term | `academic_year_id` | Cascade delete |
| Academic Year | One-to-Many | Class | `academic_year_id` | Required |
| Academic Year | One-to-Many | Student Enrollment | `academic_year_id` | Required |
| Academic Year | One-to-Many | Fees Management | `academic_year_id` | Auto-populated |
| School | One-to-Many | Student | `school_id` | Required |
| School | One-to-Many | Class | `school_id` | Required |
| School | One-to-Many | Fees | `school_id` | Required |
| Class | Many-to-Many | Student | `student_ids` | Via `class_student_rel` |
| Class | One-to-Many | Student Enrollment | `class_id` | Detailed tracking |
| Student | Many-to-One | Class | `current_class_id` | Current active class |
| Student | One-to-Many | Student Enrollment | `student_id` | Enrollment history |
| Student | One-to-Many | Fees Management | `student_id` | Computed from unique_number |
| Fees | Many-to-Many | Fees Structure | `fees_structure` | Fee line items |
| Fees | One-to-Many | Fees Management | `fees_id` | Required |
| Term | One-to-Many | Fees Management | `term_id` | Required |
| Fees Management | Many-to-Many | Fees Other | `other_fees` | Additional fees |
| Fees Management | One-to-Many | Payment Receipt | `fees_management_id` | Payment records |

## Field Dependency Graph

### Fees Management Calculation Flow

```
student_unique_number
    │
    ├─→ _compute_student_id() ──→ student_id
    │                                    │
    │                                    ├─→ student.current_class_id ──→ student_class_id
    │                                    │                                    │
    │                                    ├─→ student.school_id ──→ student_school_id
    │                                    │                                    │
    │                                    └─→ student.current_class_id.academic_year_id ──→ academic_year_id
    │
fees_id
    │
    └─→ fees_structure (M2M) ──→ Sum(amount) ──┐
                                                │
other_fees (M2M) ──→ Sum(amount) ──────────────┼─→ total_amount_due
                                                │
payment_receipt_ids ──→ Sum(amount) ───────────┘
    │
    └─→ amount_paid
            │
            └─→ _update_payment_status()
                    │
                    ├─→ if total_amount_due == amount_paid: 'paid'
                    └─→ else: 'pending'
```

## Data Flow Diagrams

### Student Enrollment Flow

```
1. Create Student
   │
   ├─→ Auto-generate unique_number (GLA{YYYY}{####})
   │
   └─→ Assign to school

2. Enroll Student
   │
   ├─→ Check for active enrollment (prevent duplicates)
   │
   ├─→ Create StudentEnrollment record
   │   ├─→ status = 'active'
   │   ├─→ enrollment_date = today
   │   └─→ Link to class and academic_year
   │
   ├─→ Update student.current_class_id
   │
   └─→ Add to class.student_ids (Many2many)
```

### Fee Management Flow

```
1. Create Fees Management
   │
   ├─→ Enter student_unique_number
   │   │
   │   └─→ Lookup student → student_id
   │       │
   │       ├─→ student.current_class_id → student_class_id
   │       ├─→ student.school_id → student_school_id
   │       └─→ term.academic_year_id → academic_year_id
   │
   ├─→ Select fees_id (template)
   │
   ├─→ Select term_id
   │
   ├─→ Optionally add other_fees
   │
   └─→ Calculate total_amount_due
       │
       ├─→ Sum(fees_structure.amount)
       ├─→ Sum(other_fees.amount)
       └─→ Subtract amount_paid (initially 0)

2. Process Payment
   │
   ├─→ Create Payment Receipt
   │   ├─→ Link to fees_management_id
   │   └─→ Enter amount
   │
   ├─→ Update amount_paid (sum of all receipts)
   │
   ├─→ Recalculate total_amount_due
   │
   └─→ Update payment_status
       ├─→ 'paid' if total_amount_due == amount_paid
       └─→ 'pending' otherwise
```

## Key Constraints & Business Rules

### 1. Student Enrollment Constraints
- **Rule:** Only one active enrollment per student
- **Enforcement:** Validation in `EnrollStudentsWizard.action_enroll_students()`
- **Status Values:** `active`, `completed`, `withdrawn`

### 2. Fee Payment Constraints
- **Rule:** Amount paid cannot exceed total amount due
- **Enforcement:** Validation in `_compute_total_amount_due()`
- **Error:** "Amount paid exceeds total amount due!"

### 3. Student Unique Number
- **Rule:** Auto-generated, format: `GLA{YYYY}{####}`
- **Generation:** On record creation via sequence
- **Sequence Code:**** `school_module.student.{year}`

### 4. Class-School Relationship
- **Rule:** Class must belong to selected school
- **Enforcement:** Validation in `BulkImport.action_import_students()`

### 5. Term-Academic Year Relationship
- **Rule:** Term belongs to one academic year
- **Cascade:** Delete term if academic year deleted

## Redundancy Mapping

### Redundant Relationship Paths

```
Path 1: Class → Student (via Many2many)
   class.student_ids (M2M)

Path 2: Class → Student (via Enrollment)
   class.enrollment_ids → student_enrollment.student_id

Path 3: Student → Class (direct reference)
   student.current_class_id (M2O)
```

**Recommendation:** Use Path 2 (Enrollment) as single source of truth, derive others.

### Redundant Stored Fields

```
Fees Management:
- student_class_id (can derive: student_id.current_class_id)
- student_school_id (can derive: student_id.school_id)
- academic_year_id (can derive: term_id.academic_year_id)
```

**Recommendation:** Convert to computed fields or remove.

---

**Diagram Version:** 1.0
**Last Updated:** Based on codebase analysis
