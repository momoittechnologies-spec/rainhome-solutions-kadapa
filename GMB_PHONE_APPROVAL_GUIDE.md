# Google Business Profile (GMB) Phone Number Approval Guide
**Client:** RainHome Solutions, Kadapa, Andhra Pradesh  
**Primary Phone:** `+91 95817 34256`  
**Secondary Phone:** `+91 98851 44966`  
**Location:** Near Anganwadi School, Built Up Road, Kadapa, AP - 516001  

---

## 1. Why Google Rejects or Hides Phone Numbers in India

In India, Google enforces strict automated phone verification filters to prevent scam listings and unauthorized lead routing.

When a phone number is added or edited on Google Business Profile (GBP), Google's algorithm attempts to **cross-verify the number against the business's authoritative online web footprint**:
1. It crawls the website linked to the GBP profile.
2. It looks for **exact NAP consistency** (Business Name, Address, and Phone Number) in the website footer, contact section, and structured `LocalBusiness` Schema JSON-LD.
3. If no website exists, or if the website lacks matching details, Google leaves the number permanently stuck in **"Under Review"**, flags it with an orange strike-through, or simply suppresses it from public Google Search and Maps results.

---

## 2. Step-by-Step Approval Protocol

### Step 1: Deploy & Link the Website
1. Host the generated `index.html` on your custom domain (e.g., `https://rainhomesolutions.in`).
2. Log into the Google Business Profile dashboard: [https://business.google.com](https://business.google.com).
3. Click on **Edit profile** > **Contact** > **Website**.
4. Enter the live website URL and click **Save**.

### Step 2: Instant Google Indexing via Google Search Console
1. Open [Google Search Console](https://search.google.com/search-console).
2. Add your website property (`https://rainhomesolutions.in`).
3. Under the URL Inspection tool, paste your homepage URL and click **Request Indexing**.
4. *Why this matters:* This forces Google’s web crawler to read the website, detect the Schema JSON-LD containing `+91 95817 34256`, and register the phone number as an official, verified business asset in Google's database.

### Step 3: Enter the Phone Number Correctly in GBP
1. Go back to your Google Business Profile dashboard.
2. Click **Edit profile** > **Contact** > **Phone number**.
3. Set the Primary phone number:
   * Select country: **India (+91)**
   * Enter: `9581734256` (displayed as `+91 95817 34256`)
4. (Optional) Under **Additional phone numbers**, enter the secondary contact:
   * Enter: `9885144966`
5. Click **Save**.
6. **IMPORTANT:** Do NOT repeatedly delete and re-enter the phone number within short intervals. This resets the automated review clock and can trigger automated spam flags.

---

## 3. Escalation / Manual Review (If Not Live within 48 Hours)

If the number is still marked as "Under Review" or rejected after 48 hours, Google requires manual documentation proof through their India Phone Verification workflow.

### Documents to Prepare (Have at least 2 ready):
1. **Physical Signage / Storefront Photo:** A clear, wide-angle photograph of the RainHome Solutions office/shop banner or site vehicle showing both the business name and phone number clearly.
2. **Official Business Registration:** 
   * Udyam (MSME) Registration Certificate, OR
   * GST Registration Certificate, OR
   * Local Municipal Trade License matching "RainHome Solutions" / Kadapa address.
3. **Address Utility Proof:** Electricity bill or registered lease agreement for the Kadapa Built Up Road location.
4. **Telecom Ownership Proof:** Mobile bill statement or telecom app profile screenshot (Airtel / Jio / Vi) verifying ownership of `95817 34256`.

---

## 4. Copy-Paste Support Ticket Template

If an appeal is needed via [Google Business Profile Help / Contact Us](https://support.google.com/business/gethelp):

> **Subject:** Request to approve official business phone number for RainHome Solutions, Kadapa
>
> **Issue Category:** Contact details > Phone number under review / rejected
>
> **Message:**
> "Dear Google Business Profile Support Team,
>
> I am writing regarding our verified business listing:
> - **Business Name:** RainHome Solutions
> - **Address:** Near Anganwadi School, Built Up Road, Kadapa, Andhra Pradesh - 516001
> - **Official Website:** https://rainhomesolutions.in
> - **Primary Phone Number:** +91 95817 34256
> - **Additional Phone Number:** +91 98851 44966
>
> Our official business phone number is currently stuck under review / not showing publicly on Google Maps and Search. 
>
> This is our registered, operational business phone line. It is prominently displayed on our official website, verified with LocalBusiness Schema markup, and visible on our physical business signage.
>
> Attached please find our supporting documents:
> 1. Photograph of business signage displaying business name and phone number.
> 2. Proof of business address and utility bill.
> 3. Telecom proof showing active ownership of this number.
>
> Kindly review and update our phone number to be visible publicly.
>
> Thank you,  
> RainHome Solutions Team"

---

## 5. Summary Checklist

- [x] Website designed with high-conversion local Kadapa branding
- [x] Exact Name, Address, and Phone (NAP) embedded across header, hero, contact, and footer
- [x] Google-compliant `LocalBusiness` / `RoofingContractor` Schema.org JSON-LD configured
- [ ] Connect custom domain (`.in` or `.com`) & deploy
- [ ] Add website URL to Google Business Profile
- [ ] Submit phone number update on Google Business Profile
- [ ] (If needed) Submit manual verification appeal with signage photo
