# Awesome Child & Dependent Tax Credits [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated reference for US taxpayers with children or dependents covering the Child Tax Credit, Child and Dependent Care Credit, Earned Income Tax Credit, Dependent Care FSA, Adoption Credit, and other family-related tax benefits for 2026. All figures cite IRS publications and official sources.

---

## Contents

- [Child Tax Credit (CTC)](#child-tax-credit-ctc)
- [Additional Child Tax Credit (ACTC)](#additional-child-tax-credit-actc)
- [Child and Dependent Care Credit (CDCC)](#child-and-dependent-care-credit-cdcc)
- [Dependent Care FSA](#dependent-care-fsa)
- [Earned Income Tax Credit (EITC)](#earned-income-tax-credit-eitc)
- [Adoption Credit](#adoption-credit)
- [Education Credits](#education-credits)
- [Head of Household Filing Status](#head-of-household-filing-status)
- [Qualifying Child & Qualifying Relative Rules](#qualifying-child--qualifying-relative-rules)
- [Python Implementations](#python-implementations)
- [Credit Stacking & Optimization](#credit-stacking--optimization)
- [See Also](#see-also)
- [Official IRS Sources](#official-irs-sources)

---

## Child Tax Credit (CTC)

The Child Tax Credit provides up to **$2,000 per qualifying child** under age 17.

### 2026 CTC Parameters

| Parameter | Amount |
|-----------|--------|
| Maximum credit per qualifying child | $2,000 |
| Refundable portion (ACTC) per child | $1,700 |
| Phase-out threshold — Single / HOH / MFS | $200,000 |
| Phase-out threshold — Married Filing Jointly | $400,000 |
| Phase-out rate | $50 per $1,000 (or fraction thereof) above threshold |

### Phase-Out Calculation

```
Reduction = ceil((MAGI - Threshold) / 1,000) × $50

CTC = max(0, ($2,000 × Qualifying Children) - Reduction)
```

**Example:** MFJ with 2 children, MAGI $430,000
```
Excess = $430,000 - $400,000 = $30,000
Reduction = ceil(30,000 / 1,000) × $50 = 30 × $50 = $1,500
CTC = max(0, $4,000 - $1,500) = $2,500
```

> **Source:** [IRS Publication 972 — Child Tax Credit](https://www.irs.gov/publications/p972) · [IRC §24](https://www.law.cornell.edu/uscode/text/26/24)

---

## Additional Child Tax Credit (ACTC)

The Additional Child Tax Credit is the **refundable portion** of the CTC — meaning it can reduce your tax liability below zero and generate a refund.

### 2026 ACTC Parameters

| Parameter | Amount |
|-----------|--------|
| Maximum refundable per child | $1,700 |
| Earned income threshold | $2,500 |
| ACTC rate (refundable portion) | 15% of earned income above $2,500 |

### ACTC Calculation

```
Earned Income Excess = max(0, Earned Income - $2,500)
Potential ACTC = Earned Income Excess × 15%
Actual ACTC = min(Potential ACTC, $1,700 × Qualifying Children, Non-Refundable CTC Unused)
```

> **Source:** [IRS Schedule 8812 — Credits for Qualifying Children](https://www.irs.gov/forms-pubs/about-schedule-8812-form-1040)

---

## Child and Dependent Care Credit (CDCC)

The Child and Dependent Care Credit helps cover costs for **childcare, daycare, and after-school programs** while you (and your spouse, if married) work or look for work.

### 2026 CDCC Parameters

| Parameter | 1 Qualifying Person | 2+ Qualifying Persons |
|-----------|--------------------|-----------------------|
| Maximum qualifying expenses | $3,000 | $6,000 |
| Credit rate range | 20%–35% | 20%–35% |
| Maximum credit (20%) | $600 | $1,200 |
| Maximum credit (35%) | $1,050 | $2,100 |

### Credit Rate Table

| AGI | Credit Rate |
|-----|------------|
| $15,000 or less | 35% |
| $15,001 – $17,000 | 34% |
| $17,001 – $19,000 | 33% |
| $19,001 – $21,000 | 32% |
| $21,001 – $23,000 | 31% |
| $23,001 – $25,000 | 30% |
| $25,001 – $27,000 | 29% |
| $27,001 – $29,000 | 28% |
| $29,001 – $31,000 | 27% |
| $31,001 – $33,000 | 26% |
| $33,001 – $35,000 | 25% |
| $35,001 – $37,000 | 24% |
| $37,001 – $39,000 | 23% |
| $39,001 – $41,000 | 22% |
| $41,001 – $43,000 | 21% |
| **$43,001 and above** | **20%** |

> The credit rate **does not phase out** above $43,000 — it remains at 20% for higher incomes. The CDCC is **non-refundable** (cannot reduce tax below $0).

### Important: Dependent Care FSA Interaction

Dependent Care FSA contributions reduce the qualifying expense limit dollar-for-dollar:

```
Eligible Expenses for CDCC = Total Care Expenses - Dependent Care FSA Used
```

**Example:** $10,000 daycare, 2 children, AGI $80,000, $5,000 DCFSA
```
DCFSA reduces expenses: $10,000 - $5,000 = $5,000 eligible
But max qualifying expenses = $6,000 (2 children)
→ Credit base = min($5,000, $6,000) = $5,000
→ Credit = $5,000 × 20% = $1,000
```

Without DCFSA: Credit = $6,000 × 20% = $1,200 (but you don't get the $5,000 DCFSA tax break)

> **Source:** [IRS Publication 503 — Child and Dependent Care Expenses](https://www.irs.gov/publications/p503)

---

## Dependent Care FSA

A Dependent Care Flexible Spending Account (DCFSA) lets employees set aside **pre-tax dollars** for qualifying dependent care expenses through payroll deduction.

### 2026 DCFSA Limits

| Filing Status | Annual Limit |
|---------------|-------------|
| Single / MFJ | $5,000 |
| Married Filing Separately | $2,500 |

### Tax Benefit of DCFSA

```
Tax Savings = DCFSA Contribution × (Federal Marginal Rate + State Rate + FICA Rate)
```

**Example:** $5,000 DCFSA, 24% federal, 5% state, 7.65% FICA
```
Tax Savings = $5,000 × (24% + 5% + 7.65%) = $5,000 × 36.65% = $1,832.50
```

> DCFSA is generally more valuable than the CDCC for taxpayers in the 22%+ bracket because DCFSA saves FICA taxes as well. CDCC is better for low-income taxpayers who qualify for the 35% rate.

### Qualifying Expenses

| Qualifies | Does Not Qualify |
|-----------|-----------------|
| Licensed daycare / childcare centers | Overnight camps |
| Au pair / nanny wages | Tutoring or education programs |
| After-school care programs | Kindergarten tuition (qualified education) |
| Summer day camps | Food or clothing |
| Care for disabled dependents (any age) | Babysitting for non-work purposes |

> **Source:** [IRS Publication 503](https://www.irs.gov/publications/p503) · [IRS Form 2441 Instructions](https://www.irs.gov/instructions/i2441)

---

## Earned Income Tax Credit (EITC)

The EITC is a **refundable** credit for low-to-moderate income workers. The credit amount increases with earned income up to a maximum, then phases out.

### 2026 EITC Maximum Credits & Income Limits

| # Qualifying Children | Max Credit | Phase-Out Begins (Single) | Phase-Out Begins (MFJ) | Income Cutoff (Single) | Income Cutoff (MFJ) |
|-----------------------|------------|--------------------------|------------------------|------------------------|----------------------|
| **0** | $649 | $10,620 | $17,250 | $19,524 | $26,214 |
| **1** | $4,328 | $23,511 | $30,141 | $43,492 | $50,434 |
| **2** | $7,152 | $23,511 | $30,141 | $49,399 | $56,341 |
| **3+** | $8,046 | $23,511 | $30,141 | $53,161 | $60,103 |

> **Investment income limit:** If investment income > $11,950 (2026), the taxpayer is **ineligible** for the EITC regardless of earned income.

> **Source:** [IRS Earned Income and Earned Income Tax Credit Tables](https://www.irs.gov/credits-deductions/individuals/earned-income-tax-credit/earned-income-and-earned-income-tax-credit-eitc-tables)

### EITC Calculation

```
Phase-In Rate (Earned Income up to Max):
  1 child:  34%
  2 children: 40%
  3+ children: 45%
  No children: 7.65%

Phase-Out Rate (Income above threshold):
  1 child:  15.98%
  2 children: 21.06%
  3+ children: 21.06%
  No children: 7.65%

EITC = min(
    Earned Income × Phase-In Rate,
    Max Credit
) × phase_out_factor
```

> The EITC uses the **greater of earned income or AGI** to determine eligibility; a high AGI (e.g., from capital gains) can reduce or eliminate the credit.

---

## Adoption Credit

The Adoption Credit helps offset the costs of adopting a child.

### 2026 Adoption Credit Parameters

| Parameter | Amount |
|-----------|--------|
| Maximum credit | $16,810 per eligible child |
| Phase-out begins (MAGI) | $252,150 |
| Phase-out complete (MAGI) | $292,150 |
| Refundable? | **No** (non-refundable; can carry forward 5 years) |
| Special needs adoption | Full $16,810 regardless of actual expenses |

### Qualifying Expenses

- Adoption fees, court costs, attorney fees
- Travel expenses (including meals and lodging)
- Other direct expenses related to legal adoption

> Expenses for **adopting a spouse's child** do not qualify.

> **Source:** [IRS Publication 968 — Tax Benefits for Adoption](https://www.irs.gov/publications/p968) · [IRS Form 8839](https://www.irs.gov/forms-pubs/about-form-8839)

---

## Education Credits

### American Opportunity Tax Credit (AOTC)

| Parameter | Amount |
|-----------|--------|
| Maximum credit | $2,500 per eligible student (first 4 years of college) |
| 40% refundable | Up to $1,000 refundable |
| Phase-out begins (Single) | $80,000 MAGI |
| Phase-out complete (Single) | $90,000 MAGI |
| Phase-out begins (MFJ) | $160,000 MAGI |
| Phase-out complete (MFJ) | $180,000 MAGI |

### Lifetime Learning Credit (LLC)

| Parameter | Amount |
|-----------|--------|
| Maximum credit | $2,000 per return (20% of up to $10,000) |
| Refundable? | No |
| Phase-out begins (Single) | $80,000 MAGI |
| Phase-out complete (Single) | $90,000 MAGI |
| Phase-out begins (MFJ) | $160,000 MAGI |
| Phase-out complete (MFJ) | $180,000 MAGI |

> AOTC and LLC **cannot both be claimed** for the same student in the same year. AOTC is generally more valuable due to partial refundability.

> **Source:** [IRS Publication 970 — Tax Benefits for Education](https://www.irs.gov/publications/p970)

---

## Head of Household Filing Status

Single parents may qualify for **Head of Household** (HOH) status, which provides:
- A larger standard deduction ($22,500 in 2026 vs. $15,000 for single)
- Lower tax brackets than single

### HOH Qualification Requirements

1. **Unmarried** (or considered unmarried) on last day of tax year
2. **Paid more than half** the cost of keeping up a home for the year
3. A **qualifying person** lived with you for more than half the year

> Divorced or separated parents: the custodial parent generally qualifies for HOH even if the non-custodial parent claims the dependency exemption.

---

## Qualifying Child & Qualifying Relative Rules

### Qualifying Child (for CTC, CDCC, EITC, HOH, dependency)

| Test | Requirement |
|------|------------|
| **Relationship** | Child, stepchild, foster child, sibling, or descendant of any of these |
| **Age** | Under 19; under 24 if full-time student; any age if permanently disabled |
| **Residency** | Lived with you more than half the year |
| **Joint return** | Cannot file a joint return (unless only to claim a refund) |
| **Support** | Did not provide more than half of own support |

### Qualifying Relative (for dependency deduction)

| Test | Requirement |
|------|------------|
| **Relationship or member of household** | Related by blood/marriage or lived with you all year |
| **Gross income** | Less than $5,050 (2026) |
| **Support** | You provided more than half of their support |
| **Not a qualifying child** | Cannot be claimed as a qualifying child by anyone |

> **Source:** [IRS Publication 501 — Dependents, Standard Deduction, and Filing Information](https://www.irs.gov/publications/p501)

---

## Python Implementations

```python
from dataclasses import dataclass
from math import ceil
from typing import Optional

# 2026 constants — Source: IRS Rev. Proc. 2025-28, IRC §24, §21, §32
CTC_MAX_PER_CHILD = 2_000
CTC_REFUNDABLE_MAX_PER_CHILD = 1_700
CTC_PHASEOUT_MFJ = 400_000
CTC_PHASEOUT_SINGLE = 200_000
ACTC_EARNED_INCOME_THRESHOLD = 2_500
ACTC_RATE = 0.15

CDCC_MAX_EXPENSES_ONE = 3_000
CDCC_MAX_EXPENSES_TWO_PLUS = 6_000

DCFSA_LIMIT_MFJ_SINGLE = 5_000
DCFSA_LIMIT_MFS = 2_500

EITC_INVESTMENT_INCOME_LIMIT = 11_950


@dataclass
class CTCResult:
    qualifying_children: int
    magi: float
    non_refundable_ctc: float
    additional_ctc_refundable: float
    total_ctc: float


def calculate_child_tax_credit(
    qualifying_children: int,
    magi: float,
    earned_income: float,
    tax_liability_before_ctc: float,
    filing_status: str = 'single',
) -> CTCResult:
    """
    Calculate Child Tax Credit + Additional Child Tax Credit (refundable portion).
    Source: IRS Publication 972, Schedule 8812
    """
    if qualifying_children == 0:
        return CTCResult(0, magi, 0, 0, 0)

    threshold = CTC_PHASEOUT_MFJ if filing_status == 'mfj' else CTC_PHASEOUT_SINGLE

    # Phase-out: $50 for each $1,000 (or fraction) above threshold
    reduction = 0.0
    if magi > threshold:
        excess = magi - threshold
        reduction = ceil(excess / 1_000) * 50

    max_ctc = CTC_MAX_PER_CHILD * qualifying_children
    tentative_ctc = max(0, max_ctc - reduction)

    # Non-refundable portion: limited to tax liability
    non_refundable = min(tentative_ctc, tax_liability_before_ctc)

    # Refundable Additional Child Tax Credit (ACTC)
    remaining_ctc = tentative_ctc - non_refundable
    max_actc = CTC_REFUNDABLE_MAX_PER_CHILD * qualifying_children
    if earned_income > ACTC_EARNED_INCOME_THRESHOLD and remaining_ctc > 0:
        potential_actc = (earned_income - ACTC_EARNED_INCOME_THRESHOLD) * ACTC_RATE
        actc = min(potential_actc, remaining_ctc, max_actc)
    else:
        actc = 0.0

    return CTCResult(
        qualifying_children=qualifying_children,
        magi=magi,
        non_refundable_ctc=non_refundable,
        additional_ctc_refundable=actc,
        total_ctc=non_refundable + actc,
    )


def cdcc_credit_rate(agi: float) -> float:
    """
    Return the Child and Dependent Care Credit rate based on AGI.
    Source: IRS Publication 503, Form 2441
    """
    # Rate steps: starts at 35% for AGI ≤ $15,000, decreases 1% per $2,000
    if agi <= 15_000:
        return 0.35
    elif agi > 43_000:
        return 0.20
    else:
        steps = int((agi - 15_000) / 2_000)
        return 0.35 - (steps + 1) * 0.01


@dataclass
class CDCCResult:
    qualifying_persons: int
    actual_care_expenses: float
    dcfsa_used: float
    eligible_expenses: float
    credit_rate: float
    credit_amount: float


def calculate_cdcc(
    agi: float,
    qualifying_persons: int,
    actual_care_expenses: float,
    dcfsa_used: float = 0.0,
) -> CDCCResult:
    """
    Calculate Child and Dependent Care Credit.
    Source: IRS Publication 503, Form 2441

    Note: Credit is non-refundable (cannot reduce tax below $0).
    DCFSA reduces the eligible expense base dollar-for-dollar.
    """
    max_expenses = CDCC_MAX_EXPENSES_ONE if qualifying_persons == 1 else CDCC_MAX_EXPENSES_TWO_PLUS
    eligible_base = min(actual_care_expenses, max_expenses)
    # DCFSA reduces eligible expenses (but not below 0)
    eligible_after_fsa = max(0, eligible_base - dcfsa_used)

    rate = cdcc_credit_rate(agi)
    credit = eligible_after_fsa * rate

    return CDCCResult(
        qualifying_persons=qualifying_persons,
        actual_care_expenses=actual_care_expenses,
        dcfsa_used=dcfsa_used,
        eligible_expenses=eligible_after_fsa,
        credit_rate=rate,
        credit_amount=credit,
    )


def dcfsa_tax_savings(
    contribution: float,
    federal_marginal_rate: float,
    state_rate: float,
    includes_fica: bool = True,
) -> dict:
    """Calculate total tax savings from Dependent Care FSA contribution."""
    fica_rate = 0.0765 if includes_fica else 0.0
    total_rate = federal_marginal_rate + state_rate + fica_rate
    savings = contribution * total_rate
    return {
        'contribution': contribution,
        'federal_savings': contribution * federal_marginal_rate,
        'state_savings': contribution * state_rate,
        'fica_savings': contribution * fica_rate,
        'total_savings': savings,
        'effective_cost': contribution - savings,
    }


# 2026 EITC tables — Source: IRS Rev. Proc. 2025-28
EITC_TABLE_2026 = {
    0: {'max_credit': 649,   'phase_in_rate': 0.0765, 'phase_out_rate': 0.0765,
        'phase_in_end_single': 8_490,  'phase_out_start_single': 10_620,
        'phase_out_start_mfj': 17_250, 'cutoff_single': 19_524, 'cutoff_mfj': 26_214},
    1: {'max_credit': 4_328, 'phase_in_rate': 0.34,   'phase_out_rate': 0.1598,
        'phase_in_end_single': 12_730, 'phase_out_start_single': 23_511,
        'phase_out_start_mfj': 30_141, 'cutoff_single': 43_492, 'cutoff_mfj': 50_434},
    2: {'max_credit': 7_152, 'phase_in_rate': 0.40,   'phase_out_rate': 0.2106,
        'phase_in_end_single': 17_880, 'phase_out_start_single': 23_511,
        'phase_out_start_mfj': 30_141, 'cutoff_single': 49_399, 'cutoff_mfj': 56_341},
    3: {'max_credit': 8_046, 'phase_in_rate': 0.45,   'phase_out_rate': 0.2106,
        'phase_in_end_single': 17_880, 'phase_out_start_single': 23_511,
        'phase_out_start_mfj': 30_141, 'cutoff_single': 53_161, 'cutoff_mfj': 60_103},
}


def calculate_eitc(
    earned_income: float,
    agi: float,
    qualifying_children: int,
    filing_status: str = 'single',
    investment_income: float = 0.0,
) -> float:
    """
    Estimate EITC amount. Uses earned income or AGI, whichever produces the lower credit.
    Source: IRS Publication 596 — Earned Income Credit
    """
    if investment_income > EITC_INVESTMENT_INCOME_LIMIT:
        return 0.0

    children = min(qualifying_children, 3)
    params = EITC_TABLE_2026[children]
    cutoff = params['cutoff_mfj'] if filing_status == 'mfj' else params['cutoff_single']
    phase_out_start = params['phase_out_start_mfj'] if filing_status == 'mfj' else params['phase_out_start_single']

    income = max(earned_income, agi)  # IRS uses greater of earned income or AGI
    if income > cutoff:
        return 0.0

    # Phase-in
    credit = min(earned_income * params['phase_in_rate'], params['max_credit'])

    # Phase-out
    if income > phase_out_start:
        reduction = (income - phase_out_start) * params['phase_out_rate']
        credit = max(0, credit - reduction)

    return credit


# --- Example ---
if __name__ == '__main__':
    # Family: MFJ, 2 kids, $95K income, $10K daycare
    ctc = calculate_child_tax_credit(
        qualifying_children=2, magi=95_000,
        earned_income=95_000, tax_liability_before_ctc=8_500, filing_status='mfj'
    )
    print(f"CTC: ${ctc.total_ctc:,.0f} (non-refundable: ${ctc.non_refundable_ctc:,.0f}, "
          f"refundable: ${ctc.additional_ctc_refundable:,.0f})")

    cdcc = calculate_cdcc(agi=95_000, qualifying_persons=2,
                          actual_care_expenses=10_000, dcfsa_used=5_000)
    print(f"CDCC: ${cdcc.credit_amount:,.0f} (rate: {cdcc.credit_rate:.0%})")

    fsa = dcfsa_tax_savings(5_000, federal_marginal_rate=0.22, state_rate=0.05)
    print(f"DCFSA savings: ${fsa['total_savings']:,.0f} (effective cost: ${fsa['effective_cost']:,.0f})")

    eitc = calculate_eitc(35_000, 35_000, 2, 'single')
    print(f"EITC (single, 2 kids, $35K): ${eitc:,.0f}")
```

---

## Credit Stacking & Optimization

Multiple credits can be claimed in the same year. Proper stacking maximizes total benefit.

### Common Credit Combinations

| Household | Credits Available | Estimated Benefit |
|-----------|------------------|------------------|
| Single parent, 1 child, $35K income | EITC + CTC/ACTC + CDCC | $5,000–$8,000 |
| MFJ, 2 children, $75K, $10K daycare | CTC + DCFSA + CDCC | $5,200–$6,000 |
| MFJ, 2 children, $95K, college student | CTC + AOTC | $6,500 |
| MFJ, 3 children, adoption this year | CTC + Adoption Credit | $22,000+ |

### Ordering Rules

Credits reduce tax liability in this IRS-specified order:
1. Non-refundable credits (CTC non-refundable portion, CDCC, AOTC non-refundable, LLC)
2. Other non-refundable credits
3. Refundable credits (ACTC, EITC, AOTC refundable $1,000)

### DCFSA vs. CDCC Decision Framework

```
IF marginal_rate >= 22% (federal) AND fica_eligible:
    → Maximize DCFSA first ($5,000), then claim CDCC on remaining expenses
ELIF agi <= $43,000 (CDCC rate > 20%):
    → CDCC may be better for the first $3,000-$6,000; DCFSA for remainder
ELSE:
    → DCFSA and CDCC both yield 20% federal benefit;
       DCFSA adds FICA savings — DCFSA is better for W-2 employees
```

---

## See Also

- **[TaxLogic Child Tax Credit Calculator](https://taxlogic.cc/tools/finance/child-tax-credit-calculator)** — Calculate your CTC, ACTC, and CDCC amounts based on your income, number of children, and childcare expenses.

---

## Official IRS Sources

| Resource | URL |
|----------|-----|
| Publication 501 — Dependents, Standard Deduction, Filing Information | https://www.irs.gov/publications/p501 |
| Publication 503 — Child and Dependent Care Expenses | https://www.irs.gov/publications/p503 |
| Publication 596 — Earned Income Credit | https://www.irs.gov/publications/p596 |
| Publication 968 — Tax Benefits for Adoption | https://www.irs.gov/publications/p968 |
| Publication 970 — Tax Benefits for Education | https://www.irs.gov/publications/p970 |
| Publication 972 — Child Tax Credit | https://www.irs.gov/publications/p972 |
| Schedule 8812 — Credits for Qualifying Children | https://www.irs.gov/forms-pubs/about-schedule-8812-form-1040 |
| Form 2441 — Child and Dependent Care Expenses | https://www.irs.gov/forms-pubs/about-form-2441 |
| EITC Tables | https://www.irs.gov/credits-deductions/individuals/earned-income-tax-credit/earned-income-and-earned-income-tax-credit-eitc-tables |

---

## Contributing

Contributions welcome — open an issue or PR. All figures must cite an IRS source. No affiliate links.

## License

CC0 1.0 Universal — public domain dedication.
