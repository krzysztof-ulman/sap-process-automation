
# SAP Process Automation with Power Automate Desktop

User-initiated desktop automation supporting SAP Fiori processing, backlog reduction, LTSD sending and exception handling.

**Author:** Krzysztof Ulman  
**Project status:** Built, tested and used operationally by the team  
**Execution model:** User-initiated execution in an active, unlocked Windows session

> This repository documents three related workflows. Business outcomes apply to the workflow suite as a whole, not exclusively to the main RIR workflow.
>
> This is a sanitized project case study, not a publicly distributed, ready-to-run SAP automation package.

## Project overview

While supporting another team with backlog reduction, I reviewed the existing process and identified an opportunity to automate repetitive SAP interactions.

With my team lead’s approval, I independently designed, built and tested three Power Automate Desktop workflows. Business rules and values were clarified with business stakeholders in Germany. My team lead performed additional testing before broader team use.

The workflows helped the team clear a backlog of approximately **50,000 material records in about one month**, without using the approved **200-hour overtime budget** estimated by team leads for manual backlog processing.

Following backlog clearance, the workflows support ongoing processing and are currently run by **2–3 users**.

## Business problem

The team had a substantial backlog alongside a continuing inflow of new records. Manual processing capacity was insufficient to consistently clear both the backlog and incoming work.

Processing involved finding records in SAP, checking relevant information and performing the appropriate action. Exceptions required different handling depending on the SAP response.

The objective was to reduce repetitive work while preserving the business decision rules and handling blocked or outdated records appropriately.

## Scope

The solution consists of three related workflows:

| Workflow | Purpose |
|---|---|
| RIR — Open records | Find records, check agreement information and execute Complete according to the implemented decision logic |
| Failed records | Retry LTSD sending and handle SAP responses |
| Positive and negative records | Send LTSDs for both categories and handle errors according to the SAP response |

The workflows do not automate the entire end-to-end process.

Users still prepare the input, sign in to SAP, start the workflow and transfer the results to a consolidated tracking file after execution.

## Process before automation

The process was performed manually through SAP.

Users located the relevant records, checked the required business information and carried out the appropriate processing or sending action.

Manual capacity was reported as up to approximately **1,000 materials per person per day**. This is an operational estimate, not a controlled timing benchmark.

Detailed manual task timings have not yet been documented.

## Technology

- Microsoft Power Automate Desktop
- SAP Fiori accessed through Google Chrome
- Microsoft Excel
- OneDrive-synchronized input folder
- Browser automation and UI selectors

Some SAP selectors contained dynamic identifiers such as `__clone` and `__item`. These selectors were simplified during development.

The solution depends on the browser extension, user environment and SAP interface.

## Operating model and data flow

```mermaid
flowchart TD
    A[User downloads SAP export] --> B[Excel file in OneDrive folder]
    B --> C[User signs in to SAP]
    C --> D[User starts the selected PAD workflow]
    D --> E[Read input records from Excel]
    E --> F[Find record in SAP using material number and LTSD]
    F --> G[Apply workflow-specific rules and actions]
    G --> H[Handle SAP responses]
    H --> I[Continue processing the input]
    I --> J[Workflow finishes]
    J --> K[User transfers results to a consolidated tracking file]
```

Where implemented, workflow results are also written to Excel. Logging differs between workflows and branches.

The diagram represents the overall operating model, not every individual action.

### Execution requirements

- The user signs in to SAP before starting.
- The Windows session must remain active and unlocked.
- No further user interaction is required during a normal run.
- After completion, the user transfers the results list to the consolidated tracking file.
- The current solution is not configured for unattended execution.
- Sleep and power-management requirements: **To be documented**.

Leaving a workstation unlocked must comply with the organization’s security policy. This repository does not recommend bypassing security controls.

## Main workflow: RIR processing

### Input and record identification

The workflow reads an Excel export and iterates through its records.

For each record, it reads:

- `Issued LTSD`
- `Product`

The searchable material number is extracted from the text between `(` and `)` in the Product field using the PAD `Crop text` action.

SAP is searched using both:

- Material number
- Issued LTSD

The pair is required because the same material can be associated with multiple LTSDs.

### Business logic

1. Search for the record in the Open view.
2. If SAP reports no matching data, continue to the next iteration without writing an additional status for that record.
3. Open the matching RIR.
4. Check Agreement using the configured business filter.
5. If matching agreement items exist, skip completion and record the corresponding outcome.
6. If no matching agreement items exist, follow the implemented Complete branch.
7. Write the workflow status and timestamp to column K, `PAD Status`.

The previously discussed 40 → 30 condition is not part of this workflow’s business logic.

### Excel row handling

`RowNumber` is initialized to 1 before the loop and incremented at the beginning of each iteration.

This aligns the first data result with Excel row 2 and preserves the `PAD Status` header in K1.

### Completion and reporting caveats

- The Complete confirmation currently relies on an Enter keystroke.
- A `Complete` value in Excel is not an independent verification that SAP successfully completed the action.
- `ProcessedCount` is incremented at the start of an iteration. It should not be interpreted as a count of successfully completed SAP actions.
- Reliable skipping of previously processed Excel rows is not claimed in this documentation.

## Failed workflow

The workflow reads its Excel input, extracts the material number from the Product text and searches the Failed view using material number and LTSD.

If no matching record is found, it continues to the next iteration.

For a matching record, it selects the record and executes `Send LTSD`.

### Response handling

| SAP response | Workflow action |
|---|---|
| Message containing `contains neutral` | Dismiss the message with Escape and continue; another attempt can be made the following day |
| `Error when sending LTSD` | Write the error and timestamp to Excel column F, then continue; another attempt can be made the following day |
| `Send terminated because reissue reason is no longer current` | Close the message, open the record and execute Complete |

A later retry is possible, but success is not guaranteed.

The workflow does not claim to schedule the next-day retry automatically.

The message about a reissue reason no longer being current is not automatically interpreted as proof that the LTSD itself has expired.

## Positive and negative workflow

This workflow attempts LTSD sending for all input records in the positive and negative categories.

Depending on the SAP error response, it either:

- Closes the record, or
- Skips the record so another attempt can be made the following day.

Its handling is similar to the Failed workflow, but identical implementation is not assumed.

**To be documented:** exact message-to-action mapping, closing action and logging behavior for this workflow.

## Testing and validation

Testing started with small batches, such as five material records.

Actions and results were:

- Checked manually in SAP
- Compared against the outputs recorded in Excel

Batch sizes were increased progressively.

I performed the initial testing, followed by additional testing by my team lead before broader team use.

The workflows subsequently ran on my workstation and those of five other users. They were previously used regularly by five users; ongoing processing is now handled by 2–3 users.

### Evidence boundaries

The following are not currently available in this repository:

- A formal error-rate measurement
- A complete scenario-coverage report
- A controlled manual-versus-automated timing study
- An independent success check for every Complete action

Operational use demonstrates practical adoption, not guaranteed error-free execution.

## Business outcomes and metrics

The following outcomes are based on the author’s account of team operations and the planning estimate provided by team leads.

| Metric | Reported result | Interpretation |
|---|---|---|
| Backlog cleared | Approximately 50,000 material records | Outcome supported by all three workflows |
| Clearance period | About one month | Approximate operational timeframe |
| Approved overtime budget | 200 hours | Team leads’ estimate for manual backlog reduction |
| Budgeted overtime used for backlog clearance | 0 hours | The approved overtime allocation was not used |
| Current users | 2–3 | Users running workflows for incoming work |
| Manual capacity | Up to approximately 1,000 materials per person per day | Reported estimate |
| Automated batch capacity | Approximately 3,000 materials in an after-work run | Reported batch size; run duration not documented |

### How to interpret the overtime result

The project avoided using an approved 200-hour overtime budget.

This is **not** presented as:

- A measured minimum saving of 200 labor hours
- A measured financial saving
- A calculation of net labor savings after development and support

The manual daily capacity and automated batch size use different time bases. They therefore do not establish a measured “3× faster” result.

### Future measurement

A comparable timing study should record:

- Number of records and their complexity
- Manual processing time
- Automated elapsed runtime
- Human preparation, supervision and reporting time
- Exception handling and rework
- Confirmed successful outcomes
- Maintenance and support effort

Net human time saved should compare equivalent workloads and subtract all human effort required by the automated process.

## My contribution

I personally:

- Identified the automation opportunity while helping another team reduce its backlog
- Obtained my team lead’s approval to develop the solution
- Designed, built and tested all three workflows
- Implemented record identification using material number and LTSD
- Implemented workflow-specific SAP response handling
- Simplified selectors affected by dynamic SAP identifiers
- Supported use on other users’ workstations

Business stakeholders in Germany helped clarify the business rules and values.

My team lead provided additional testing and validation.

## Limitations and risks

- Manual export preparation, sign-in, startup and final reporting remain necessary.
- An active, unlocked Windows session is required in the current configuration.
- Browser extension availability and configuration affect execution.
- A browser-extension communication issue occurred during an earlier transfer to another workstation. Subsequent operation was confirmed by users.
- SAP UI or selector changes may require maintenance.
- Foreground keystrokes introduce sensitivity to focus and session state.
- Complete confirmation is not claimed to be fully reliable in every situation.
- Excel status values do not independently prove SAP action success.
- Detailed exception handling for the positive and negative workflow remains to be documented.
- The available evidence does not establish formal enterprise production certification.

## Confidentiality and publication

Permission to publish the project description and stated business figures was confirmed by the author.

Public content must still exclude:

- Internal SAP URLs
- Customer or supplier information
- Real LTSD identifiers and material numbers
- Original SAP exports
- User-specific file paths
- Credentials, tokens and session information
- Selectors containing internal data

Screenshots require anonymization before publication.

Any future examples will use synthetic data rather than modified production exports.

Flow exports are not included in the initial documentation release. Publication of executable assets requires a separate permissions and content review.

## Planned improvements

The following are proposals, not implemented features:

- Add an explicit SAP success check before recording a successful completion
- Replace focus-dependent confirmation where supported by reliable UI interaction
- Separate attempted, skipped, failed and confirmed-success counters
- Document all response branches in the positive and negative workflow
- Add verified resume and duplicate-processing protection
- Consolidate reporting to reduce manual result transfer
- Create a documented test matrix using synthetic inputs
- Measure comparable manual and automated workloads
- Assess a security-approved unattended execution model, including licensing and environment requirements

## Repository contents

This initial release contains project documentation.

Planned additions:

- Polish README
- Detailed workflow documentation
- Sanitized screenshots
- Synthetic input examples
- Proposed test cases and sample logs
- Change history

No executable flow package or production input data is distributed in this initial version.

## Author

**Krzysztof Ulman**


