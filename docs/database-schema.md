# Database Schema & Data Layer — Bidwai Centering Plates Module

## 1. Database Engine & Configuration

The **Bidwai Centering Plates** module uses a dual-environment relational database configured via `dj-database-url` in `backend/config/settings.py`:

* **Production:** PostgreSQL hosted on **Neon** (`DATABASE_URL` injected via environment variables)
* **Local Development:** SQLite (`backend/db.sqlite3`) fallback when `DATABASE_URL` is unset
* **Workspace Scoping:** All centering records link to the `Business` tenant (`business_type="centering"`), isolating centering plate inventory, contractor ledgers, rental dispatches, returns, payments, and proof photos at the row level[cite: 44, 45].

---

## 2. Entity-Relationship Overview

```text
+-------------------+       1:N       +-------------------+
|     Business      |---------------->|     Customer      |
| (centering)       |                 | (Contractors)     |
+---------+---------+                 +---------+---------+
          |                                     |
          | 1:N                                 | 1:N
          v                                     v
+-------------------+       1:N       +-------------------+       1:N       +-------------------+
|     Inventory     |---------------->|  RentalDispatch   |---------------->|   RentalReturn    |
| (New & Old Plates)|                 | (Outward Challan) |                 | (Inward Batch)    |
+-------------------+                 +---------+---------+                 +-------------------+
                                                |
                                                | 1:N
                                                +-------------------------->+-------------------+
                                                                            | ContractorPayment |
                                                                            | & Bill Photos     |
                                                                            +-------------------+
```

---

## 3. Core Models (`models.py`)

### A. `businesses/models.py` — Centering Tenant Workspace
Identifies the **Bidwai Centering Plates** workspace (`business_type="centering"`) used to scope all queries and records[cite: 44].

```python
from django.db import models


class Business(models.Model):
    BUSINESS_TYPES = [
        ("centering", "Centering"),
    ]

    name = models.CharField(max_length=100)
    business_type = models.CharField(max_length=20, choices=BUSINESS_TYPES, default="centering")
    description = models.TextField(blank=True)
    phone = models.CharField(max_length=20, blank=True)
    address = models.TextField(blank=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.name
```

---

### B. `customers/models.py` — Centering Contractors
Stores centering contractors, contact numbers, and construction site addresses[cite: 44].

```python
from django.db import models
from businesses.models import Business


class Customer(models.Model):
    business = models.ForeignKey(
        Business,
        on_delete=models.CASCADE,
        related_name="customers",
    )
    name = models.CharField(max_length=150)
    phone = models.CharField(max_length=20, blank=True)
    site_address = models.CharField(max_length=255, blank=True)
    notes = models.TextField(blank=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["name"]

    def __str__(self):
        return f"{self.name} ({self.business.name})"
```

---

### C. `inventory/models.py` — Centering Plate Stock
Tracks yard inventory and monthly rental rates for **New Plate** (₹40/month) and **Old Plate** (₹30/month)[cite: 44]:
* `selling_price`: Monthly rental rate per plate (`40.00` or `30.00`)[cite: 44]
* `opening_stock`: Total plates owned by the yard[cite: 44]
* `remaining_bags`: Plates currently available in the yard[cite: 44]

```python
from django.db import models
from businesses.models import Business


class Inventory(models.Model):
    PRODUCT_TYPES = [
        ("New Plate", "New Plate"),
        ("Old Plate", "Old Plate"),
    ]

    STATUS_CHOICES = [
        ("Active", "Active"),
        ("Inactive", "Inactive"),
    ]

    business = models.ForeignKey(
        Business,
        on_delete=models.CASCADE,
        related_name="inventory_items",
    )
    product_name = models.CharField(max_length=200)
    product_type = models.CharField(max_length=50, choices=PRODUCT_TYPES)
    selling_price = models.DecimalField(max_digits=10, decimal_places=2)
    opening_stock = models.PositiveIntegerField()
    remaining_bags = models.PositiveIntegerField()
    description = models.TextField(blank=True, null=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default="Active")
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.product_name
```

---

### D. `sales/models.py` — Rental Ledger, Payments, Proof Photos & Signals
Implements the immutable append-only dispatch/return ledger, pro-rata daily rent math ($\text{Monthly Rate} \div 30$), contractor rent payments, bill photo storage, and automated yard stock & Cloudinary cleanup signals[cite: 44, 45].

```python
import os
from decimal import Decimal

import cloudinary.uploader
from django.conf import settings
from django.db import models
from django.db.models.signals import post_delete, pre_delete, pre_save
from django.dispatch import receiver
from django.utils import timezone

from businesses.models import Business
from customers.models import Customer
from inventory.models import Inventory


class RentalDispatch(models.Model):
    """Immutable log every time centering plates go OUT to a contractor."""

    business = models.ForeignKey(
        Business,
        on_delete=models.CASCADE,
        related_name="rental_dispatches",
    )
    contractor = models.ForeignKey(
        Customer,
        on_delete=models.CASCADE,
        related_name="dispatches",
    )
    product = models.ForeignKey(
        Inventory,
        on_delete=models.PROTECT,
        related_name="rental_dispatches",
    )
    quantity_issued = models.PositiveIntegerField()
    monthly_rate = models.DecimalField(max_digits=10, decimal_places=2)
    issue_date = models.DateField(default=timezone.localdate)
    note = models.CharField(max_length=255, blank=True)
    tempo_image = models.ImageField(upload_to="centering/tempo/", blank=True, null=True)
    signature_image = models.ImageField(upload_to="centering/signatures/", blank=True, null=True)
    created_by = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="created_rental_dispatches",
    )
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-issue_date", "-created_at"]

    @property
    def daily_rate(self):
        return self.monthly_rate / Decimal("30")

    @property
    def quantity_returned(self):
        return sum(r.quantity_returned for r in self.returns.all())

    @property
    def quantity_remaining(self):
        return self.quantity_issued - self.quantity_returned

    def calculate_billing(self, as_of_date=None):
        as_of_date = as_of_date or timezone.localdate()
        rate_per_day = self.daily_rate

        returned_rent = Decimal("0.00")
        for ret in self.returns.all():
            days = max(1, (ret.return_date - self.issue_date).days)
            returned_rent += Decimal(ret.quantity_returned) * Decimal(days) * rate_per_day

        active_days = max(0, (as_of_date - self.issue_date).days)
        active_rent = Decimal(self.quantity_remaining) * Decimal(active_days) * rate_per_day

        return {
            "daily_rate": round(rate_per_day, 4),
            "returned_rent": round(returned_rent, 2),
            "active_rent": round(active_rent, 2),
            "total_rent": round(returned_rent + active_rent, 2),
            "active_days": active_days,
        }

    def __str__(self):
        return f"{self.contractor.name} - {self.product.product_name} ({self.quantity_issued})"


class RentalReturn(models.Model):
    """Immutable log every time plates come BACK from a contractor."""

    dispatch = models.ForeignKey(
        RentalDispatch,
        on_delete=models.CASCADE,
        related_name="returns",
    )
    quantity_returned = models.PositiveIntegerField()
    return_date = models.DateField(default=timezone.localdate)
    damaged_count = models.PositiveIntegerField(default=0)
    note = models.CharField(max_length=255, blank=True)
    created_by = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="created_rental_returns",
    )
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-return_date", "-created_at"]

    def __str__(self):
        return f"Return {self.quantity_returned} for Dispatch #{self.dispatch_id}"


class ContractorPayment(models.Model):
    """Records rent payments received from a contractor."""

    PAYMENT_MODE_CHOICES = [
        ("Cash", "Cash"),
        ("UPI", "UPI"),
        ("Bank Transfer", "Bank Transfer"),
    ]

    business = models.ForeignKey(
        Business,
        on_delete=models.CASCADE,
        related_name="contractor_payments",
    )
    contractor = models.ForeignKey(
        Customer,
        on_delete=models.CASCADE,
        related_name="payments",
    )
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    payment_date = models.DateField(default=timezone.localdate)
    payment_mode = models.CharField(max_length=20, choices=PAYMENT_MODE_CHOICES, default="Cash")
    note = models.CharField(max_length=255, blank=True)
    created_by = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="created_contractor_payments",
    )
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-payment_date", "-created_at"]

    def __str__(self):
        return f"{self.contractor.name} - ₹{self.amount} ({self.payment_date})"


class ContractorBillPhoto(models.Model):
    """Stores physical challan / bill photo proofs linked to a contractor."""

    business = models.ForeignKey(
        Business,
        on_delete=models.CASCADE,
        related_name="contractor_bill_photos",
    )
    contractor = models.ForeignKey(
        Customer,
        on_delete=models.CASCADE,
        related_name="bill_photos",
    )
    image = models.ImageField(upload_to="centering/bills/")
    bill_date = models.DateField(default=timezone.localdate)
    note = models.CharField(max_length=255, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-bill_date", "-created_at"]


# --- Lifecycle & Storage Signals ---

def _delete_cloudinary_file(field_file):
    if field_file and getattr(field_file, "name", None):
        public_id, _ = os.path.splitext(field_file.name)
        try:
            cloudinary.uploader.destroy(public_id, invalidate=True)
        except Exception:
            pass


@receiver(post_delete, sender=RentalDispatch)
def cleanup_dispatch_images_on_delete(sender, instance, **kwargs):
    _delete_cloudinary_file(instance.tempo_image)
    _delete_cloudinary_file(instance.signature_image)


@receiver(pre_save, sender=RentalDispatch)
def cleanup_dispatch_images_on_clear(sender, instance, **kwargs):
    if not instance.pk:
        return
    try:
        old = RentalDispatch.objects.get(pk=instance.pk)
    except RentalDispatch.DoesNotExist:
        return
    if old.tempo_image and old.tempo_image != instance.tempo_image:
        _delete_cloudinary_file(old.tempo_image)
    if old.signature_image and old.signature_image != instance.signature_image:
        _delete_cloudinary_file(old.signature_image)


@receiver(post_delete, sender=ContractorBillPhoto)
def cleanup_bill_photo_on_delete(sender, instance, **kwargs):
    _delete_cloudinary_file(instance.image)


@receiver(pre_delete, sender=Customer)
def restore_plates_on_contractor_delete(sender, instance, **kwargs):
    for dispatch in instance.dispatches.select_related("product").all():
        unreturned = dispatch.quantity_remaining
        if unreturned > 0:
            product = dispatch.product
            product.remaining_bags = min(
                product.opening_stock,
                product.remaining_bags + unreturned,
            )
            product.save(update_fields=["remaining_bags"])
```

---

## 4. Data Integrity & Centering Billing Rules

| Mechanism | Implementation | Purpose |
| :--- | :--- | :--- |
| **Atomic Yard Stock Locks** | `@transaction.atomic` + `select_for_update()` | Guarantees concurrent dispatches, edits, and partial returns never corrupt `Inventory.remaining_bags`[cite: 44, 45]. |
| **Damaged Plate Isolation** | `RentalReturn.damaged_count` | Deducts returned units from contractor liability while excluding bent/broken plates from re-entering rentable yard stock (`remaining_bags`)[cite: 44]. |
| **Pro-Rata Daily Rent Math** | $\text{Daily Rate} = \frac{\text{Monthly Rate}}{30}$ | Locks rent on completed return batches using $\max(1, \text{return\_date} - \text{issue\_date})$ while computing live running rent on plates remaining at the site[cite: 44]. |
| **Net Unpaid Balance** | $\max(0, \text{Total Rent} - \sum \text{Payments})$ | Tracks exact remaining contractor dues and marks accounts settled once all plates are returned and unpaid balance reaches `₹0.00`[cite: 45]. |
| **Orphan Asset Cleanup** | `post_delete` / `pre_save` Django signals | Automatically deletes removed or replaced tempo, signature, and bill photos from Cloudinary CDN[cite: 44]. |
| **Deletion Stock Recovery** | `pre_delete` on `Customer` | Restores unreturned plates back to `Inventory.remaining_bags` (capped at `opening_stock`) if a contractor record is deleted[cite: 44]. |