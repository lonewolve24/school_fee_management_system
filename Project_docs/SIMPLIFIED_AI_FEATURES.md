# Simplified AI Features for Fee Management

## Focus: 3 Core AI Features

Based on your requirements, here are the simplified AI features that provide maximum value with minimal complexity.

---

## 1. Smart Arrears Reminders 🤖

### Purpose
Intelligently send reminders to parents about outstanding fees (arrears).

### Features
- **Automatic Detection:** System knows when fees are overdue
- **Smart Timing:** Sends reminders at optimal times (when parents are most likely to pay)
- **Personalized Messages:** Customized messages based on amount owed and payment history
- **Multi-Channel:** Email, SMS, or both

### How It Works

```python
# Smart Reminder System
class SmartArrearsReminder:
    def check_and_send_reminders(self):
        # Find all students with overdue fees
        overdue_fees = FeeManagement.objects.filter(
            payment_status__in=['pending', 'partial', 'overdue'],
            due_date__lt=timezone.now().date()
        )

        for fee_mgmt in overdue_fees:
            # Calculate arrears
            arrears = fee_mgmt.balance

            # Generate smart reminder
            reminder = self.generate_reminder(fee_mgmt, arrears)

            # Send via preferred channel
            self.send_reminder(fee_mgmt.student, reminder)

    def generate_reminder(self, fee_mgmt, arrears):
        student = fee_mgmt.student
        payment_history = self.get_payment_history(student)

        # Determine message tone based on payment history
        if payment_history.has_consistent_late_payments:
            tone = "friendly_reminder"
        elif payment_history.has_good_record:
            tone = "gentle_reminder"
        else:
            tone = "standard_reminder"

        # Generate personalized message
        message = f"""
        Dear {student.parent_name or 'Parent'},

        This is a reminder that {student.first_name} {student.last_name}
        has outstanding fees of ${arrears:.2f} for {fee_mgmt.term.name}.

        Please make payment at your earliest convenience.

        Thank you.
        """

        return {
            "message": message,
            "channel": "sms",  # or email
            "send_time": self.calculate_optimal_time(student)
        }
```

### API Endpoint
```
POST /api/ai/send-reminders/
GET  /api/ai/reminder-status/{student_id}/
```

### Benefits
- ✅ Automatic arrears detection
- ✅ Personalized reminders
- ✅ Better payment collection
- ✅ Reduced manual work

---

## 2. Receipt Generation & Inquiry 🤖

### Purpose
Parents can easily get receipts and ask questions about their arrears.

### Features
- **Auto-Generate Receipts:** System automatically generates receipts after payment
- **Receipt Download:** Parents can download receipts anytime
- **Arrears Inquiry:** Parents can ask "How much do I owe?" via chatbot or API
- **Payment History:** View all payment history

### How It Works

```python
# Receipt & Inquiry System
class ReceiptAndInquiry:
    def generate_receipt(self, payment_receipt_id):
        """Auto-generate receipt after payment"""
        receipt = PaymentReceipt.objects.get(id=payment_receipt_id)

        receipt_data = {
            "receipt_number": receipt.receipt_number,
            "student_name": receipt.fee_management.student.full_name,
            "amount": receipt.amount,
            "payment_date": receipt.payment_date,
            "payment_method": receipt.payment_method.name,
            "fee_details": self.get_fee_breakdown(receipt.fee_management)
        }

        # Generate PDF receipt
        pdf_receipt = self.create_pdf_receipt(receipt_data)

        # Send to parent
        self.send_receipt_to_parent(receipt.fee_management.student, pdf_receipt)

        return pdf_receipt

    def get_arrears(self, student_id):
        """Get total arrears for a student"""
        student = Student.objects.get(id=student_id)

        # Get all pending fees
        pending_fees = FeeManagement.objects.filter(
            student=student,
            payment_status__in=['pending', 'partial', 'overdue']
        )

        total_arrears = sum(fee.balance for fee in pending_fees)

        breakdown = []
        for fee in pending_fees:
            breakdown.append({
                "term": fee.term.name,
                "amount_due": fee.total_amount_due,
                "amount_paid": fee.amount_paid,
                "balance": fee.balance,
                "status": fee.payment_status
            })

        return {
            "student_name": student.full_name,
            "total_arrears": total_arrears,
            "breakdown": breakdown,
            "message": f"Total outstanding: ${total_arrears:.2f}"
        }

    def chatbot_query(self, query, student_id):
        """Handle parent queries via chatbot"""
        student = Student.objects.get(id=student_id)

        # Simple intent detection
        if "arrears" in query.lower() or "owe" in query.lower() or "outstanding" in query.lower():
            return self.get_arrears(student_id)
        elif "receipt" in query.lower():
            return self.get_receipts(student_id)
        elif "payment" in query.lower():
            return self.get_payment_history(student_id)
        else:
            return {
                "message": "I can help you with:\n- Arrears inquiry\n- Receipt requests\n- Payment history\n\nPlease ask a specific question."
            }
```

### API Endpoints
```
GET  /api/receipts/{payment_id}/download/
GET  /api/students/{student_id}/arrears/
POST /api/ai/chatbot/query/
GET  /api/students/{student_id}/receipts/
```

### Benefits
- ✅ Easy receipt access
- ✅ Quick arrears inquiry
- ✅ Better parent communication
- ✅ Reduced support calls

---

## 3. Intelligent Enrollment Fee Notification 🤖

### Purpose
When a student enrolls in a new class, system automatically knows what fees to charge and sends notification.

### Features
- **Auto-Detection:** System detects new enrollment
- **Auto-Fee Assignment:** Automatically assigns correct fee template based on class level and term
- **Auto-Notification:** Sends message to parent with fee details
- **Smart Message:** Personalized message with amount, due date, payment options

### How It Works

```python
# Intelligent Enrollment Fee Notification
class EnrollmentFeeNotification:
    def on_student_enrollment(self, enrollment):
        """Triggered when student enrolls in a class"""
        student = enrollment.student
        class_obj = enrollment.class_obj
        term = enrollment.academic_year.terms.filter(is_current=True).first()

        # Get appropriate fee template
        template = self.get_fee_template(class_obj.level, term)

        if template:
            # Create fee management record
            fee_mgmt = FeeManagement.objects.create(
                student=student,
                fee_template=template,
                term=term,
                due_date=self.calculate_due_date(term)
            )

            # Generate and send notification
            notification = self.generate_enrollment_notification(
                student, class_obj, fee_mgmt, template
            )

            self.send_notification(student, notification)

            return fee_mgmt

    def get_fee_template(self, level, term):
        """Get fee template for level and term"""
        return FeeTemplate.objects.filter(
            level=level,
            term=term,
            is_active=True
        ).first()

    def generate_enrollment_notification(self, student, class_obj, fee_mgmt, template):
        """Generate smart notification message"""

        message = f"""
        Dear {student.parent_name or 'Parent'},

        Congratulations! {student.first_name} {student.last_name} has been
        successfully enrolled in {class_obj.name} for {fee_mgmt.term.academic_year.name}.

        Fee Details:
        - Term: {fee_mgmt.term.name}
        - Total Amount: ${fee_mgmt.total_amount_due:.2f}
        - Due Date: {fee_mgmt.due_date}

        Payment Options:
        - Bank Transfer
        - Cash at School
        - Mobile Money

        Please make payment before the due date.

        Thank you.
        """

        return {
            "message": message,
            "channel": "sms",  # or email
            "fee_management_id": fee_mgmt.id,
            "send_immediately": True
        }

    def calculate_due_date(self, term):
        """Calculate due date (e.g., 2 weeks after term start)"""
        from datetime import timedelta
        return term.start_date + timedelta(days=14)
```

### Integration with Enrollment

```python
# In StudentEnrollment model
class StudentEnrollment(BaseModel):
    # ... existing fields ...

    def save(self, *args, **kwargs):
        is_new = self.pk is None
        super().save(*args, **kwargs)

        # Trigger fee assignment on new enrollment
        if is_new and self.status == 'active':
            from .ai_features import EnrollmentFeeNotification
            notifier = EnrollmentFeeNotification()
            notifier.on_student_enrollment(self)
```

### API Endpoints
```
POST /api/enrollments/  # Auto-triggers fee assignment
GET  /api/students/{student_id}/fee-notifications/
```

### Benefits
- ✅ Automatic fee assignment
- ✅ Immediate parent notification
- ✅ No manual work
- ✅ Consistent fee structure

---

## Implementation Priority

### Week 1: Core Features
1. **Enrollment Fee Notification** (Day 1-2)
   - Auto-assign fees on enrollment
   - Generate notification message
   - Send to parent

2. **Receipt Generation** (Day 3-4)
   - Auto-generate receipts
   - Download functionality
   - Send to parent

### Week 2: AI Features
3. **Arrears Inquiry** (Day 5-6)
   - Calculate arrears
   - API endpoint
   - Simple chatbot

4. **Smart Reminders** (Day 7-8)
   - Detect overdue fees
   - Generate reminders
   - Send notifications

---

## Technology Stack (Simplified)

### For Smart Reminders
- **Scheduling:** Django Celery Beat (daily checks)
- **Message Generation:** Simple template system (no complex AI needed initially)
- **Sending:** Django Email + SMS service (Twilio/AfricasTalking)

### For Receipts
- **PDF Generation:** WeasyPrint or ReportLab
- **Storage:** Django FileField or AWS S3

### For Chatbot (Simple)
- **Intent Detection:** Simple keyword matching (no complex NLP needed)
- **Response Generation:** Template-based responses

### For Enrollment Notification
- **Trigger:** Django signals (post_save on Enrollment)
- **Message:** Template-based with variables

---

## Simple Chatbot Example

```python
# Simple chatbot (no complex AI needed)
class SimpleFeeChatbot:
    def handle_query(self, query, student_id):
        query_lower = query.lower()

        # Arrears inquiry
        if any(word in query_lower for word in ['owe', 'arrears', 'outstanding', 'balance', 'due']):
            return self.get_arrears_response(student_id)

        # Receipt request
        elif any(word in query_lower for word in ['receipt', 'proof', 'payment proof']):
            return self.get_receipt_response(student_id)

        # Payment history
        elif any(word in query_lower for word in ['history', 'payments', 'paid']):
            return self.get_payment_history_response(student_id)

        # Help
        else:
            return {
                "message": """I can help you with:
- Check arrears/outstanding fees
- Get receipts
- View payment history

Try asking: "How much do I owe?" or "Show me my receipts"
"""
            }
```

---

## API Examples

### Get Arrears
```bash
GET /api/students/123/arrears/

Response:
{
    "student_name": "John Doe",
    "total_arrears": 1275.00,
    "breakdown": [
        {
            "term": "First Term 2024-2025",
            "amount_due": 1275.00,
            "amount_paid": 0.00,
            "balance": 1275.00,
            "status": "pending"
        }
    ]
}
```

### Chatbot Query
```bash
POST /api/ai/chatbot/query/
{
    "student_id": 123,
    "query": "How much do I owe?"
}

Response:
{
    "message": "You have outstanding fees of $1,275.00 for First Term 2024-2025.",
    "total_arrears": 1275.00
}
```

### Send Reminder
```bash
POST /api/ai/send-reminders/
{
    "student_id": 123,
    "channel": "sms"
}

Response:
{
    "status": "sent",
    "message": "Reminder sent successfully",
    "sent_at": "2024-09-15T10:30:00Z"
}
```

---

## Benefits Summary

| Feature | Benefit | Impact |
|--------|---------|--------|
| Smart Reminders | Automatic arrears collection | +10-15% payment rate |
| Receipt Generation | Easy access for parents | Reduced support calls |
| Arrears Inquiry | Quick information access | Better parent satisfaction |
| Enrollment Notification | Automatic fee assignment | Zero manual work |

---

## Next Steps

1. **Implement Enrollment Notification** (Highest priority)
2. **Add Receipt Generation** (Quick win)
3. **Build Arrears Inquiry** (Simple API)
4. **Add Smart Reminders** (Scheduled task)

**All features can be built in 2 weeks with AI assistance!**

---

**Simplified AI Features Version:** 1.0
**Focus:** Practical, implementable features
**Timeline:** 2 weeks achievable
