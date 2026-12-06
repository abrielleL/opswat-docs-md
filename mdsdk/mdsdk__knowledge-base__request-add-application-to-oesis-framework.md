<!-- source: https://www.opswat.com/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework -->

# Request Add Application to OESIS Framework

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Overview](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#overview)

You can ask OPSWAT to add support for an application, or for a newer version of an application that is already supported, directly from the My OPSWAT Portal. The feature is called **OESIS Submission**, and it replaces requests by email or support case.

Your request goes straight to the OESIS team. Each submission gets its own Submission ID. You can follow its status in the portal at any time, you receive an email whenever your action is needed and when the result is ready, and you can download a report with the result of each option you requested.

## [When to Use OESIS Submission](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#when-to-use-oesis-submission)

| You need | What to do |
| --- | --- |
| Support for a new application | Create a submission in the portal |
| Support for a newer version of a supported application, when that version is not yet supported | Create a submission in the portal |
| Support for a specific architecture, edition or language build of a supported application | Create a submission in the portal and describe what you need in **Additional information** |
| A capability that is missing for an application that is already supported (for example, detection works but patching does not) | Create a submission in the portal and select only the missing options |
| Help with an unexpected result or an error on an application that is already supported | Open a support case |
| A faster review of a submission you already created | Open a support case and include the Submission ID (see Need It Faster? below) |

## [Before You Start](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#before-you-start)

Have the following ready. It makes the review faster.

- **A My OPSWAT Portal account that is a member of your organization.** If you do not have an account yet, sign up first. If the OEM Portal section is not visible after you sign in, your account is not yet a member of your organization in the portal.
- **The installer for the exact version you need, or a public download link to it.** At least one of the two is required, because OPSWAT tests the application with that installer.
- **A license key or license file,** if the application needs one to enable all of its features.
- **The support you need:** Detection, Patch, Vulnerability, App Removal, or a combination. If the application is already supported for some of them, you only need the missing ones.
- **A technical contact (optional):** someone on your side who can answer questions about the application.

## [Submit Your Request](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#submit-your-request)

### [Step 1: Open OESIS Submission](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#step-1-open-oesis-submission)

1. Sign in to the [My OPSWAT Portal](https://my.opswat.com/portal/oem-portal/oesis-submission).
2. In the left menu, select **OEM Portal**, then **OESIS Submission**.
3. Select **Add Submission**.

### [Step 2: Choose the Submission Type](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#step-2-choose-the-submission-type)

Under **Submission Type**, select **Add Application to OESIS Framework**. The rest of the form appears. One submit creates one submission.

### [Step 3: Provide the Installer](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#step-3-provide-the-installer)

Provide the installer for the exact version you need in either or both of these ways. At least one is required.

- **Application Package:** upload the installer. One file, up to 5 GB, of a type accepted for the operating system (see the table below).
- **Download URL:** a public http(s) link to the installer.

| Operating system | Accepted file types |
| --- | --- |
| Windows | .exe, .msi, .msix |
| macOS | .dmg, .pkg, .mpkg |
| Linux | .deb, .rpm, .run, .appimage, .tar.gz, .tgz |

**Package and URL:** if you provide both, OPSWAT uses the Download URL, so make sure it points to the same installer and version. OPSWAT checks the link right after it receives your submission. If the application cannot be downloaded or installed from the link, your submission moves to **Info requested**, and you correct the link or upload the package with **Edit & resubmit**.

### [Step 4: Describe the Application](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#step-4-describe-the-application)

- **Application name** and **Version:** the version must be the exact version of the installer.
- **Operating system:** Windows, macOS or Linux. One operating system per submission.
- **App category:** select the main category of your application. If it fits more than one category, one submission with the main category is enough: the OESIS team can add it to the other categories.

When you upload a package, the name, version and operating system are detected and filled in for you. Check that they are correct. If you provide only a Download URL, enter them yourself.

### [Step 5: Select the Support You Need](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#step-5-select-the-support-you-need)

Under **Supported options**, select at least one option. If the application is already supported for some options, select only the ones that are missing.

| Option | What it covers |
| --- | --- |
| **Detection** | Detection, compliance and remediation capabilities |
| **Patch** | Patch management capabilities |
| **Vulnerability** | Vulnerability assessment capabilities |
| **App Removal** | Application removal capabilities |

**Important:** your application is added only if every option you select passes testing. If an option does not pass, OPSWAT first asks you to fix the issue (**Info requested**). Select only the support you need.

### [Step 6: Add Details for Our Team](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#step-6-add-details-for-our-team)

- **License key (optional):** enter the key as text or upload a license file (up to 5 MB), not both. It allows OPSWAT to test all the features of the application.
- **Additional information (optional):** anything that helps testing, such as installation steps, test accounts or known limitations. Use this field as well for anything specific about your request, for example a particular architecture or edition, or a capability you need.
- **Technical Contacts (optional):** select **Add contact** to name the people on your side who can help OPSWAT with technical questions. If you add no contact, OPSWAT contacts the person who created the submission.

### [Step 7: Submit](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#step-7-submit)

Select **Add Submission**. Your request appears under **My Submissions** with a Submission ID, for example AA-2026-00014. Keep the Submission ID: you need it if you contact OPSWAT about this request.

## [Track Your Submission](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#track-your-submission)

Open **OESIS Submission** to see your requests and their current status. The page shows the latest status each time you open or refresh it.

| Status | What it means | What to do |
| --- | --- | --- |
| **Submitted** | Your request was sent to OPSWAT | Nothing |
| **Received** | OPSWAT has your submission and its files. It is waiting for a reviewer | Nothing |
| **Under Review** | The OESIS team is reviewing your submission. This status is also set after you resubmit | Nothing |
| **In Progress** | Testing is underway | Nothing |
| **Info requested** | OPSWAT found an issue (for example, an option did not pass testing) or needs more information, a different file or a working Download URL | Use **Edit & resubmit** within 30 days |
| **Completed** | Testing is finished with the result **PASSED**: every option you selected passed, and the application is now in OESIS content | Select **Download Report** |
| **Rejected** | The submission is closed and the application is not added. The reason is shown on the submission | Select **Download Report**, address the reason and create a new submission |

You receive an email when your submission moves to **Info requested**, **Rejected** or **Completed**.

### [If OPSWAT Requests More Information](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#if-opswat-requests-more-information)

- The submission shows the reviewer's note and the date, and you receive the note by email.
- Open the submission and select **Edit & resubmit**. You can change any field except the submission type. Files you do not replace are kept.
- The submission keeps the same Submission ID and returns to **Under Review**.
- Resubmit within 30 days. Otherwise the submission is closed automatically, with the status **Rejected**.
- Only the person who created the submission can edit and resubmit it.

### [When Your Submission Is Completed](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#when-your-submission-is-completed)

- Every option you selected passed testing, and the application is supported in the OESIS Framework.
- The submission shows a **Supported Date**: the date the application was included in OESIS content.
- Select **Download Report** for the result of each option.

### [If Your Submission Is Rejected](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#if-your-submission-is-rejected)

- Before rejecting a submission, OPSWAT sets it to **Info requested** and asks you to fix the issue. It is rejected only if the issue is not fixed, or if there is no response within 30 days.
- The submission shows the reason and the date. Nothing is added to OESIS content.
- Select **Download Report** for the result of each option.
- To have the application added, address the reason and any option marked **Not supported**, then create a new submission. It gets a new Submission ID.

### [Your Report](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#your-report)

The report is available when the submission is **Completed** or **Rejected**. **Download Report** gives you a .zip file that contains the report as a PDF. The result applies only to the version and operating system that were tested. Each option has one of these results:

| Result | What it means |
| --- | --- |
| **Supported** | The option passed testing and was added to the OESIS Framework |
| **Verified** | The option passed testing but was not added, because another option you requested did not pass |
| **Not supported** | The option did not pass testing. The report gives the reason |
| **Not tested** | The option was requested but not tested |
| **Not requested** | The option was not part of your submission |

OPSWAT does not provide an estimated completion time for submissions. The current status is always available in the portal.

## [Need It Faster?](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#need-it-faster)

Submissions cannot be marked as urgent in the portal, and writing "urgent" in **Additional information** does not escalate a request. If you need a submission reviewed faster, open a support case, select **OESIS Framework** as the product, and include the Submission ID. Our support team will follow up on the submission with the OESIS team and keep you updated in the case.

## [Tips for a Smooth Review](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#tips-for-a-smooth-review)

- Create one submission for each application version and operating system.
- Provide the installer, or a working download link, for the exact version you want supported.
- Select only the support options you need.
- Add the license key or license file whenever the application needs one.
- Use **Additional information** generously: installation steps, test accounts and known limitations save time.
- Answer requests for more information within 30 days.

## [When to Open a Support Case Instead](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#when-to-open-a-support-case-instead)

Open a support case when:

- you need support for a new operating system or operating system version;
- an application that is already supported returns an unexpected result or an error;
- you need a submission reviewed faster;
- you cannot provide either the installer or a download link for the application;
- you have a question about the OESIS Framework.

When you open the case, select **OESIS Framework** as the product. This routes your case directly to the dedicated SDK team.

## [Frequently Asked Questions](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#frequently-asked-questions)

I already have an open request with OPSWAT Support. Do I need to submit it again?

If our team is already working on your request, you do not need to submit it again. We will let you know if a submission is needed. New requests are submitted through the portal.

I cannot provide the installer or a download link. What should I do?

OPSWAT needs the installer to test the application, either uploaded or through a download link. If the request comes from one of your own customers, ask them for the installer or a link to it before you create the submission. If you cannot provide either, for example for a product you do not own and cannot download, open a support case so our team can discuss the options with you.

My installer is not a single file, or it is larger than 5 GB. What should I do?

Provide a download link if one is available, and describe the situation in **Additional information**. Our team will work with you to find a solution.

The application is already supported for some options. What do I select?

Select only the options that are missing. For example, if detection already works but patching does not, select **Patch** only.

Do I need a separate submission for each option?

No. Select all the options you need in one submission. Keep in mind that the application is added only if every option you select passes testing.

My application fits more than one category. Do I need several submissions?

No. One submission with the main category is enough. The OESIS team can add the application to the other categories.

My submission was rejected. Can I correct it?

A rejected submission is closed and cannot be edited. Address the reason shown on the submission and any option marked **Not supported** in the report, then create a new submission.

Can I cancel or delete a submission?

No. A submission cannot be cancelled or removed after it is created.

Can my colleagues see the submissions I created?

Members of your organization who have the **OESIS Submission - Organization Submissions** permission can view them under **Organization Submissions**. Only the person who created a submission can edit and resubmit it.

Who can I contact with questions about a submission?

Email oesis-addapp@opswat.com and include the Submission ID. To have a submission reviewed faster, open a support case instead.

Can I request OESIS OK Certification the same way?

Yes. Select **OESIS OK Certification** as the submission type. See [Submit OESIS OK Certification](https://www.opswat.com/docs/mdsdk/knowledge-base/submit-oesis-ok-certification) for the details.

## [Related Articles](/docs/mdsdk/knowledge-base/request-add-application-to-oesis-framework#related-articles)

- [Submit OESIS OK Certification](https://www.opswat.com/docs/mdsdk/knowledge-base/submit-oesis-ok-certification)
- [Understanding OESIS Support Charts](https://www.opswat.com/docs/mdsdk/knowledge-base/understanding-oesis-support-charts)

If further assistance is required, please open a support case and select OESIS Framework as the product.
