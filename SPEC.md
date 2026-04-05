# Quote Builder - Specification

## Project Overview
- **Name:** Quote Builder
- **Type:** Single-page web app (MVP)
- **Purpose:** Tool for freelancers to generate professional quotes with line items and export to clipboard
- **Target Users:** Freelancers, contractors, small service providers

## UI/UX Specification

### Layout Structure
- Single centered card (max-width: 640px)
- Sections: Header, Client Info, Line Items, Totals, Actions
- Mobile-first responsive

### Visual Design
- **Background:** #0D111C (deep navy)
- **Card background:** #161B22
- **Primary accent:** #00E599 (mint green)
- **Text primary:** #E6EDF3
- **Text secondary:** #8B949E
- **Border:** #30363D
- **Font:** Outfit (Google Fonts)
- **Spacing:** 16px base unit

### Components
- Text inputs with dark styling
- Line items table with editable fields
- Add/Remove buttons for line items
- Copy to clipboard button (mint accent)
- Clear form button (secondary)
- Subtotal, tax (optional), total display

## Functionality Specification

### Core Features
1. Client name input
2. Project title input
3. Line items: description, quantity, rate, line total (auto-calculated)
4. Add new line item
5. Remove line item
6. Auto-calculate line totals (qty × rate)
7. Auto-calculate grand total
8. Copy formatted quote to clipboard
9. localStorage auto-save on changes
10. Load saved draft on page load

### Data Handling
- All data stored in localStorage
- Key: "quoteBuilderDraft"
- Format: JSON object with all form fields

### Edge Cases
- Empty line items ignored in copy
- Zero quantities/rates treated as zero
- Graceful handling of corrupted localStorage

## Acceptance Criteria
- [ ] Dark theme with mint accent visible
- [ ] Outfit font loads correctly
- [ ] Can add/remove line items
- [ ] Totals calculate automatically
- [ ] Copy produces formatted text quote
- [ ] Draft persists across page refresh
- [ ] Responsive on mobile (< 640px)
