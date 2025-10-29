# Aortic Dissection Detection Engine - Clickable Prototype

## Overview
An interactive medical decision-support tool that flags high-risk aortic dissection cases at ER triage based on patient symptoms and risk factors.

## How to Use the Prototype

### 1. Open the Prototype
Simply open `aortic-dissection-prototype.html` in any modern web browser (Chrome, Firefox, Safari, Edge).

### 2. Test with the Example Scenario (Mr. Park)

To test the engine with the PRD example case, uncomment line 656 in the HTML file:
```javascript
// window.addEventListener('DOMContentLoaded', loadExampleCase);
```

Or manually enter:
- **Name:** Mr. Park
- **Age:** 58
- **Gender:** Male
- **Chief Complaint:** Chest + Back Pain
- **Pain Description:** Check "Tearing" and "Sharp"
- **Risk Factors:** Check "Hypertension" and "Unequal Pulses/BP"
- **Vitals:** BP 160, HR 88
- Click **"Analyze Risk"**

### 3. Expected Behavior

#### High Risk (2+ risk factors):
- Red pulsing alert box appears
- Risk score calculated and displayed
- Detected risk factors listed
- Urgent recommendations provided:
  - Order CT Angio immediately
  - Page surgery
  - Control BP
  - IV access
- Critical contraindications highlighted (no tPA/anticoagulation)
- Action buttons: "Order CT Angio" and "Page Surgery"
- Outcome tracking: Record if dissection was confirmed or ruled out

#### Low Risk (<2 factors):
- Green "Low Risk Assessment" message
- Standard workup recommendations
- Outcome tracking: Record if assessment was correct or a miss

## Key Features Implemented

### 1. Risk Calculation Engine
The engine calculates risk based on:
- **Age >50:** +1 point
- **Chest/Back Pain:** +1 point
- **Pain descriptors:**
  - Tearing: +2 (highly specific)
  - Sharp: +1
  - Sudden: +1
  - Radiating: +1
- **Risk factors:**
  - Hypertension: +1
  - Marfan/Ehlers-Danlos: +2 (very high risk)
  - Aneurysm history: +2
  - Unequal pulses/BP: +2 (highly specific)
  - Syncope: +1
- **Elevated BP (>140):** +1

**Alert Threshold:** Risk Score ≥ 2 triggers high-risk alert

### 2. Interactive Alerts
- Pulsing red alert box for high-risk cases
- Clear visual hierarchy
- Clinical action items with urgency indicators
- Contraindication warnings

### 3. Feedback Loop (Machine Learning Ready)
After analysis, clinicians can record outcomes:
- **High Risk Cases:**
  - ✅ Dissection Confirmed (true positive)
  - ❌ Ruled Out (false positive)
- **Low Risk Cases:**
  - ✅ Correct - No Dissection (true negative)
  - ⚠️ Missed - Was Dissection (false negative)

Outcome data is logged to console (in production, would POST to backend for ML refinement).

### 4. Clinical Reference Information
- Stanford Classification (Type A vs B)
- Mortality statistics
- Misdiagnosis rates
- Clinical pearls

## Testing Scenarios

### Scenario 1: High Risk (Should Alert)
- Age: 65
- Complaint: Chest pain
- Descriptors: Tearing, sudden
- Risk: Hypertension, unequal pulses
- **Expected:** HIGH RISK alert

### Scenario 2: Very High Risk (Should Alert)
- Age: 52
- Complaint: Back pain
- Descriptors: Tearing, radiating
- Risk: Marfan syndrome, aneurysm history
- **Expected:** HIGH RISK alert with very high score

### Scenario 3: Low Risk (Should NOT Alert)
- Age: 35
- Complaint: Chest pain
- Descriptors: Sharp only
- Risk: None
- **Expected:** Low risk message

### Scenario 4: Borderline (Threshold Test)
- Age: 45 (no points)
- Complaint: Chest pain (+1)
- Descriptors: Sharp (+1)
- Risk: None
- **Expected:** Risk score = 2, should trigger alert

## Customization

### Adjust Risk Threshold
In the JavaScript section (line ~530), find:
```javascript
if (riskScore >= 2) {
```
Change `2` to adjust sensitivity:
- Lower (e.g., 1) = more sensitive, more false positives
- Higher (e.g., 3) = more specific, fewer false positives but might miss cases

### Modify Risk Weights
Adjust the point values in the `analyzeRisk()` function:
```javascript
if (tearing) {
    riskScore += 2; // Change this value
    detectedFactors.push('Tearing pain sensation (highly specific)');
}
```

### Add New Risk Factors
1. Add checkbox in HTML form
2. Add logic in `analyzeRisk()` function
3. Update point calculation

## Technical Details

- **Technology:** Pure HTML/CSS/JavaScript (no dependencies)
- **Responsive:** Works on desktop and mobile
- **Browser Support:** All modern browsers
- **File Size:** ~24KB single file
- **No Backend Required:** Runs entirely client-side for prototyping

## Clinical Accuracy Note

This is a **prototype for demonstration purposes**. Risk scoring is simplified for the demo. In a production system:
- Risk weights should be validated against clinical data
- ML model should be trained on real ER cases
- Integration with EHR/EMR systems required
- Regulatory approval (FDA) needed for clinical use
- Continuous validation and refinement with outcome data

## Next Steps for Production

1. **Backend Integration:**
   - REST API for risk calculation
   - Database for outcome tracking
   - ML pipeline for model refinement

2. **EHR Integration:**
   - HL7/FHIR interfaces
   - Auto-populate from patient records
   - Send alerts to provider pagers/apps

3. **Clinical Validation:**
   - Retrospective validation on past cases
   - Prospective clinical trial
   - Sensitivity/specificity optimization

4. **Regulatory:**
   - FDA 510(k) or De Novo submission
   - Clinical decision support software classification
   - HIPAA compliance

## Files
- `aortic-dissection-prototype.html` - Main prototype (single file application)
- `AORTIC-DISSECTION-README.md` - This file

## Support
For questions or issues with the prototype, refer to the inline comments in the HTML file.

---

**Remember:** This tool is designed to **augment**, not replace, clinical judgment. Always correlate with physical exam, history, and imaging.
