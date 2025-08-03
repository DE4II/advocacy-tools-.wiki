# WCAG2ICT Outline

## 1. Purpose
- Extend WCAG 2.x concepts to **non-web ICT** (e.g., documents and software).
- Align with accessibility policies (e.g., EN 301 549, Section 508).

---

## 2. Scope and Limitations
- Applies to **non-web documents** (PDFs, Word, etc.) and **software applications** (desktop, mobile).
- Excludes web-based content.
- Does not change or extend WCAG requirements.

---

## 3. Key Principles

### Perceivable
- **Text Alternatives** (1.1.1): Applies to images in documents and UI elements in software.
- **Time-based Media** (1.2): Applies to embedded video/audio.
- **Adaptable** (1.3): Headings, lists, and semantic structure apply to documents.
- **Distinguishable** (1.4): Contrast, text resizing, and color use are relevant in software UIs.

### Operable
- **Keyboard Accessibility** (2.1): Must be operable without a mouse.
- **Enough Time** (2.2): Timed activities in software must allow time extensions.
- **Seizures and Physical Reactions** (2.3): No flashing content in videos or software.
- **Navigable** (2.4): Logical navigation order, labels, and focus indicators in apps.

### Understandable
- **Readable** (3.1): Use clear language in UI text and documents.
- **Predictable** (3.2): UI elements should behave consistently.
- **Input Assistance** (3.3): Error messages and suggestions in forms apply to non-web contexts.

### Robust
- **Compatible** (4.1): Ensure interoperability with assistive technologies via accessibility APIs.

---

## 4. Success Criteria Status Mapping
Each WCAG SC is categorized as:

- **Applies**: Can be directly applied to non-web ICT.
- **Applies with interpretation**: Needs contextual adaptation.
- **Does not apply**: Not relevant in non-web ICT.

Example:

| WCAG SC | Applies | Notes |
|---------|---------|-------|
| 1.1.1 Non-text Content | ✅ | For images in documents/apps |
| 2.4.1 Bypass Blocks | ❌ | Not applicable outside of web |
| 4.1.2 Name, Role, Value | ✅ | Applies to UI components in software |

---

## 5. Practical Examples

### Non-Web Documents
- Tagged PDFs with proper heading structure (1.3.1)
- Alt text for images (1.1.1)
- High contrast mode in PDF readers (1.4.x)

### Software
- Keyboard-operable menus (2.1.1)
- Error suggestions in form dialogs (3.3.3)
- Compatible with screen readers via ARIA or native APIs (4.1.2)

---

## 6. References & Companion Documents
- WCAG 2.0 / 2.1
- EN 301 549
- Section 508 (U.S.)
- ATAG (Authoring Tool Accessibility Guidelines)
- UAAG (User Agent Accessibility Guidelines)
