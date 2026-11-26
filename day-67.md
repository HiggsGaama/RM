---
layout: default
title: Day 67 - Exam Day Protocol & Post-Exam Credential Verification
---

[Index](index.md) | [Previous](day-66.md) | [Next](day-68.md)

# Day 67: Exam Day Protocol & Post-Exam Credential Verification

Certification day requires systematic psychological, technical, and operational execution. After mastering the cloud architecture blueprints and completing both practice assessments, you must execute the **Exam Day Protocol** flawlessly and immediately complete the **Post-Exam Credential Verification** process to showcase your certified status on LinkedIn and GitHub.

Today's drill outlines the definitive pre-exam checklist, in-exam psychological strategies, and provides an executable Python 3.12 script to generate verified portfolio badges.

---

## 1. First-Principles Concept Breakdown

### The Pearson VUE OnVUE Online Proctoring Protocol

Taking the AI-102 exam remotely via Pearson VUE OnVUE requires strict compliance with physical and technical security rules:

```
┌────────────────────────────────────────────────────────┐
│ 24 Hours Prior to Exam                                 │
│  ├── Run the OnVUE System Test on the exam laptop.    │
│  ├── Verify webcam, microphone, and internet speed.    │
│  └── Disconnect secondary monitors and external docks. │
├────────────────────────────────────────────────────────┤
│ 30 Minutes Prior to Check-in                           │
│  ├── Clear the desk completely (no paper, pens, mugs). │
│  ├── Have government-issued photo ID ready.            │
│  └── Silence and place mobile phone out of reach.      │
├────────────────────────────────────────────────────────┤
│ During the Exam                                        │
│  ├── Keep face centered in webcam frame at all times.  │
│  ├── Do not read questions aloud (proctors flag audio).│
│  └── Pacing: Checkpoint Q20 by min 35, Q40 by min 75.  │
└────────────────────────────────────────────────────────┘
```

---

## 2. Post-Exam Credential Verification Pipeline

Upon passing the AI-102 exam:
1. **Microsoft Learn Profile Sync**: Your exam score report appears within minutes; the certification reflects on your Microsoft Learn profile within 24–48 hours.
2. **Credly Digital Badge**: Claim the official **Microsoft Certified: Azure AI Engineer Associate** digital badge via Credly.
3. **LinkedIn Credential Verification**: Add the certification to your LinkedIn profile under **Licenses & Certifications** with the unique Credly verification URL:
   - **Name**: `Microsoft Certified: Azure AI Engineer Associate`
   - **Issuing Organization**: `Microsoft`
   - **Issue Date**: Current Month/Year
   - **Credential ID**: Your unique Microsoft Certification Number
   - **Credential URL**: `https://www.credly.com/badges/<your-badge-guid>/public_url`

---

## 3. Hands-On Lab: Generating Verified Portfolio Badges

We will write an executable Python script `generate_credential_badges.py` that formats Markdown badge snippets and HTML embeds for your GitHub profile README and portfolio website.

### Implementation: `generate_credential_badges.py`

```python
"""
Automated Credential Verification Badge Generator
Generates portfolio-ready Markdown & HTML badges for Microsoft Certified: Azure AI Engineer Associate.
"""

from dataclasses import dataclass


@dataclass(frozen=True)
class CertificationMetadata:
    certification_name: str
    exam_code: str
    issuing_body: str
    credly_badge_id: str
    credential_id: str


def generate_portfolio_markdown(cert: CertificationMetadata) -> str:
    credly_url = f"https://www.credly.com/badges/{cert.credly_badge_id}/public_url"
    shield_badge_url = "https://img.shields.io/badge/Microsoft%20Certified-Azure%20AI%20Engineer%20Associate-blue?logo=microsoftazure&logoColor=white"

    return f"""
<!-- ============================================================== -->
<!-- Certified Azure AI Engineer Associate Portfolio Snippet        -->
<!-- ============================================================== -->
### 🏆 Professional Certifications

[![Azure AI Engineer Associate]({shield_badge_url})]({credly_url})

- **Credential**: [{cert.certification_name} ({cert.exam_code})]({credly_url})
- **Issuing Body**: {cert.issuing_body}
- **Verification URL**: [Verify on Credly]({credly_url})
- **Credential ID**: `{cert.credential_id}`

```markdown
<!-- Embed directly into your GitHub Profile README.md -->
<a href="{credly_url}">
  <img src="https://images.credly.com/size/340x340/images/3e52bb96-51f7-4180-a681-30ec39a4891d/azure-ai-engineer-associate-600x600.png" width="120" alt="Azure AI Engineer Associate" />
</a>
```
"""


if __name__ == "__main__":
    my_cert = CertificationMetadata(
        certification_name="Microsoft Certified: Azure AI Engineer Associate",
        exam_code="AI-102",
        issuing_body="Microsoft",
        credly_badge_id="3e52bb96-51f7-4180-a681-30ec39a4891d",  # Example guid
        credential_id="MS-AI102-889124A"
    )

    badge_snippet = generate_portfolio_markdown(my_cert)
    print("=== Generated Portfolio Badge Snippet ===")
    print(badge_snippet)
```

### Execution & Verification
Run the badge generator:
```bash
python generate_credential_badges.py
```

### Expected Output
```text
=== Generated Portfolio Badge Snippet ===

<!-- ============================================================== -->
<!-- Certified Azure AI Engineer Associate Portfolio Snippet        -->
<!-- ============================================================== -->
### 🏆 Professional Certifications

[![Azure AI Engineer Associate](https://img.shields.io/badge/Microsoft%20Certified-Azure%20AI%20Engineer%20Associate-blue?logo=microsoftazure&logoColor=white)](https://www.credly.com/badges/3e52bb96-51f7-4180-a681-30ec39a4891d/public_url)

- **Credential**: [Microsoft Certified: Azure AI Engineer Associate (AI-102)](https://www.credly.com/badges/3e52bb96-51f7-4180-a681-30ec39a4891d/public_url)
- **Issuing Body**: Microsoft
- **Verification URL**: [Verify on Credly](https://www.credly.com/badges/3e52bb96-51f7-4180-a681-30ec39a4891d/public_url)
- **Credential ID**: `MS-AI102-889124A`
```

---

## 4. Verification Checklist

- [ ] Complete the OnVUE technical system test on your exam machine 24 hours in advance.
- [ ] Review the time management pacing schedule (Q20 at min 35, Q40 at min 75).
- [ ] Understand how to claim and publish your Credly digital badge upon passing.
- [ ] Run `generate_credential_badges.py` and prepare your GitHub profile badge embed.

---

[Index](index.md) | [Previous](day-66.md) | [Next](day-68.md)
