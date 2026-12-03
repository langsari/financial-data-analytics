# Integrated Financial Data Analytics Framework: Gartner Analytics Ascendancy Model + Microsoft TDSP

## Overview
Modern financial organizations generate large volumes of data from transactions, customer accounts, lending activities, payments, market prices, and economic indicators. Turning these data into useful decisions requires more than a collection of analytical algorithms. It requires a structured process that connects business objectives, data engineering, analytical methods, model development, deployment, and ongoing evaluation.

This framework combines Gartner's Analytics Ascendancy Model—Descriptive, Diagnostic, Predictive, and Prescriptive Analytics—with Microsoft's Team Data Science Process (TDSP). Gartner's model explains the increasing analytical questions that an organization can answer, while TDSP provides a repeatable project lifecycle for delivering data science solutions. An explicit Input → Processing → Output (IPO) structure connects the two perspectives and shows how outputs from one activity become inputs to the next.

A credit-risk analytics use case is used throughout this document to demonstrate the framework. The same architecture can be adapted to fraud detection, customer analytics, liquidity monitoring, portfolio analysis, and financial forecasting.

## 1. Business Context and Framework Rationale

Financial institutions must make decisions under uncertainty. A lender, for example, needs to understand its historical loan performance, identify the causes of late payments, estimate the likelihood of future default, and select actions that balance risk, customer outcomes, and business objectives.

A fragmented analytics approach can produce disconnected reports and models. Descriptive reports may not inform predictive models, while predictive scores may not be translated into operational decisions. The integrated framework addresses this problem by linking analytical maturity to a managed data science lifecycle.

## 1.1 Framework Objectives

The framework aims to:

1. Translate a financial business problem into measurable analytical objectives.

2. Establish reliable processes for acquiring, understanding, and preparing financial data.

3. Apply the appropriate analytical level to answer business questions.

4. Develop, validate, and document statistical and machine learning models.

5. Convert model outputs into explainable business recommendations.

6. Deploy analytical outputs into a usable workflow and monitor their performance.

7. Support governance, privacy, security, fairness, and reproducibility throughout the project.

## 1.2 Core Design Principle

Gartner and TDSP serve different but complementary purposes:

- Gartner Analytics Ascendancy Model: defines what kind of question the analysis answers.

- Microsoft TDSP: defines how a data science project is organized and delivered.

- IPO structure: defines what information enters an activity, what processing occurs, and what output is produced.

The combination creates a business-oriented, technically organized, and traceable analytics workflow.

## 2. Gartner Analytics Ascendancy Model

- The Gartner Analytics Ascendancy Model is commonly described through four levels of analytics. Each level builds on the information and understanding developed at earlier levels.

- Analytics Level	Core Question	Purpose	Credit-Risk Example

- Descriptive	What happened?	Summarize historical performance and current conditions	How many loans became overdue last quarter?

- Diagnostic	Why did it happen?	Investigate contributing factors and relationships	Which customer or loan characteristics are associated with overdue payments?

- Predictive	What is likely to happen?	Estimate future outcomes using statistical or machine learning models	Which applicants may have a higher probability of default?

- Prescriptive	What should be done?	Compare possible actions and support decisions under constraints	What review, verification, or lending action is appropriate for a given risk profile?

## 2.1 Descriptive Analytics: Understanding Historical Performance

Descriptive analytics organizes historical data into summaries, reports, and visualizations. It establishes a factual picture of the financial activity being studied.

### Typical inputs

- Loan applications and repayment records.

- Customer and account attributes that are authorized for analysis.

- Historical balances, payment amounts, and delinquency indicators.

- Time periods, product categories, and portfolio segments.

### Processing

- Data validation and aggregation.

- Calculation of counts, rates, totals, averages, and distributions.

- Trend analysis by month, product, or customer segment.

- Dashboard and report development.

### Outputs

- Loan volume and approval summaries.

- Delinquency and repayment-rate reports.

- Portfolio performance dashboards.

- Documented data-quality findings.

Example: A bank reports that the percentage of loans reaching 30 days past due increased during a particular quarter. This identifies what happened, but does not by itself explain why.

## 2.2 Diagnostic Analytics: Understanding Contributing Factors

Diagnostic analytics investigates patterns and potential explanations behind observed outcomes. It can use segmentation, comparisons, statistical tests, correlation analysis, and carefully designed investigations.

### Typical inputs

- Descriptive reports and identified performance changes.

- Customer, loan, repayment, and economic variables.

- Relevant business definitions and contextual information.

### Processing

- Compare repayment outcomes across meaningful segments.

- Examine relationships between variables.

- Investigate missing values, unusual observations, and data-quality issues.

- Use statistical analysis and visual exploration to identify possible contributing factors.

### Outputs

- Findings about patterns associated with late payment.

- Segment-level risk observations.

- Hypotheses for further testing.

- A documented set of candidate model features.

Example: Analysis may show that overdue rates differ across loan types and repayment-history groups. These are associations, not proof of causation; further investigation is needed before making causal claims.

## 2.3 Predictive Analytics: Estimating Future Outcomes

Predictive analytics uses historical data to estimate an unknown or future outcome. Machine learning models can support this stage when the target, features, and validation design are appropriate.

### Typical inputs

- A prepared dataset with a clearly defined target variable.

- Candidate features identified during exploration.

- Historical examples with known outcomes.

- A defined prediction horizon and evaluation criteria.

### Processing

- Split data into training, validation, and test sets using a design appropriate to the data.

- Train candidate models such as Logistic Regression, Decision Trees, Random Forest, or gradient-boosted trees.

- Tune model parameters without using the final test set.

- Evaluate discrimination, calibration, error rates, and stability.

- Examine explainability and subgroup performance.

### Outputs

- Predicted probabilities or risk scores.

- Model evaluation report.

- Feature contribution or explanation summaries.

- Model card documenting intended use, limitations, and validation.

Example: A model estimates the probability that a loan will become delinquent within a specified period. The probability is an estimate, not a guarantee, and should not be interpreted without its validation context.

## 2.4 Prescriptive Analytics: Supporting Appropriate Actions

Prescriptive analytics compares possible actions using predictive outputs, business rules, constraints, and the consequences of decisions. In financial settings, recommendations must also comply with applicable laws, policies, and human-review requirements.

### Typical inputs

- Validated predictions and uncertainty information.

- Business objectives and operational constraints.

- Approved lending policies and regulatory requirements.

- Cost estimates for different types of decision error.

### Processing

- Define feasible actions and policy constraints.

- Compare expected costs and benefits of alternative actions.

- Apply decision rules and escalation thresholds approved by the institution.

- Include human review and an appeal or correction process where appropriate.

- Monitor outcomes after decisions are implemented.

### Outputs

- Decision-support recommendations.

- Review or verification queues.

- Scenario and sensitivity analyses.

- Documented policy rules and decision records.

Example: A higher estimated risk may trigger additional verification or manual review rather than automatic rejection. The final action must follow approved policy and applicable law.

## 3. Microsoft Team Data Science Process (TDSP)

Microsoft's Team Data Science Process (TDSP) is a structured methodology for organizing data science projects. It supports collaboration, reproducibility, project documentation, and the movement of a solution from business understanding toward deployment and acceptance.

This framework uses the commonly presented TDSP lifecycle phases:

1. Business Understanding

2. Data Acquisition and Understanding

3. Modeling

4. Deployment

5. Customer Acceptance

Project governance, version control, documentation, and communication should continue throughout all phases rather than being treated as a final activity.

## 3.1 Business Understanding

The team defines the business problem, stakeholders, scope, constraints, and success criteria.

### Credit-risk activities

- Define the business question and intended users.

- Define the target outcome, such as default within a specified observation window.

- Agree on the prediction point and prediction horizon.

- Identify the cost of false positives and false negatives.

- Establish privacy, fairness, legal, and operational constraints.

Deliverables: business problem statement, project charter, measurable success criteria, and initial risk assessment.

## 3.2 Data Acquisition and Understanding

The team identifies data sources, obtains authorized access, examines data quality, and prepares an initial understanding of the dataset.

### Credit-risk activities

- Identify approved loan, repayment, and customer data sources.

- Review data dictionaries and field definitions.

- Check completeness, consistency, duplicates, and unusual values.

- Examine target-label quality and class balance.

- Identify sensitive or restricted fields and establish appropriate controls.

Deliverables: data inventory, data dictionary, data-quality report, exploratory analysis, and prepared analytical dataset.

## 3.3 Modeling

The team builds, trains, validates, and compares candidate models.

### Credit-risk activities

- Establish a simple baseline model.

- Build candidate classification models.

- Use suitable cross-validation or time-aware validation.

- Compare models using metrics such as precision, recall, F1-score, ROC-AUC, and PR-AUC.

- Check probability calibration, stability, and subgroup performance.

- Document model assumptions and limitations.

Deliverables: reproducible notebooks or scripts, trained model, evaluation report, and model documentation.

## 3.4 Deployment

The validated solution is integrated into an operational or demonstration environment.

### Credit-risk activities

- Package the model and preprocessing pipeline.

- Define how new data are validated and scored.

- Provide an interface, batch process, or API for authorized users.

- Record model versions, input definitions, outputs, and errors.

- Establish monitoring for data drift, model performance, and operational failures.

Deliverables: deployed or demonstrable application, technical documentation, monitoring plan, and release record.

## 3.5 Customer Acceptance

Stakeholders review whether the solution meets the agreed business requirements and can be used responsibly.

### Credit-risk activities

- Demonstrate the workflow to business and risk stakeholders.

- Confirm that outputs are understandable and useful.

- Review model limitations and decision controls.

- Collect feedback and resolve critical issues.

- Obtain documented acceptance or define further work.

Deliverables: acceptance report, user guidance, feedback log, and future improvement plan.

## 4. Integrating Gartner Analytics With TDSP

The two models can be combined by mapping Gartner's analytical questions to the TDSP activities that create and operationalize the required outputs. The mapping is iterative rather than strictly one-to-one: a TDSP phase may support multiple analytics levels, and 
findings may send the project back to an earlier phase.

- TDSP Phase	Main Gartner Alignment	Integrated Activity	Key Output

- Business Understanding	Descriptive and Prescriptive	Establish the current business situation, desired outcomes, decision context, and constraints	Business problem and success criteria

- Data Acquisition and Understanding	Descriptive and Diagnostic	Acquire, profile, clean, and investigate financial data	Trusted analytical dataset and data-quality findings

- Modeling	Diagnostic and Predictive	Test relationships, engineer features, train models, and validate predictions	Validated analytical and predictive models

- Deployment	Predictive and Prescriptive	Deliver model outputs through a controlled workflow and decision-support interface	Operational scoring or analytics solution

- Customer Acceptance	All four levels	Confirm that reports, explanations, predictions, and recommendations meet stakeholder needs	Accepted solution and improvement backlog

## 4.1 Integrated Lifecycle

The lifecycle begins with a business question and proceeds through data preparation, analysis, model development, deployment, and acceptance. It should include feedback loops: a data-quality issue may require renewed acquisition work, weak model performance may require 
revised features, and stakeholder feedback may change the business objective.

- flowchart TD

A [Business Understanding] --> B [Data Acquisition and Understanding]

B --> C[Descriptive Analytics]

C --> D[Diagnostic Analytics]

D --> E[Modeling and Predictive Analytics]

E --> F[Deployment]

F --> G[Prescriptive Decision Support]

G --> H[Customer Acceptance]

H --> I[Monitoring and Improvement]

I --> B

I --> A

## 5. Financial Analytics Architecture: Input → Processing → Output

The IPO structure makes each activity explicit. It clarifies what data are required, what work is performed, and what artifact or decision-support output is produced.

Stage	Input	Processing	Output

Business definition	Business needs, stakeholder requirements, policy constraints	Define scope, target, users, and success measures	Project charter and analytical questions

- Data acquisition	Authorized financial records and reference data	Extract, validate, document, and control access	Data inventory and raw data

- Data preparation	Raw data, data dictionary, quality rules	Clean, transform, join, and create features	Prepared analytical dataset

- Descriptive analysis	Prepared historical data	Aggregate, summarize, and visualize	Reports, KPIs, and dashboards

- Diagnostic analysis	KPIs, segments, and candidate variables	Compare groups, investigate patterns, test hypotheses	Findings and candidate predictors

- Predictive modeling	Labeled data and feature set	Train, validate, calibrate, and compare models	Predictions, risk scores, and model report

- Prescriptive support	Predictions, costs, constraints, and approved policies	Evaluate scenarios and apply controlled decision rules	Recommendations and review actions

- Deployment and acceptance	Validated solution and user requirements	Integrate, test, document, demonstrate, and obtain feedback	Deployed solution and acceptance record

- Monitoring	Production inputs, predictions, outcomes, and feedback	Monitor data quality, drift, performance, and operational issues	Monitoring reports and improvement actions

## 6. End-to-End Credit-Risk Use Case

## 6.1 Problem Definition

A financial institution wants to improve its understanding of credit risk by using historical loan and repayment information. The project investigates whether a machine learning model can estimate the likelihood of a defined adverse credit outcome and provide useful information for authorized human decision-makers.

The project should define the outcome precisely. For example, the target might be whether an account becomes 90 days past due within a specified period after origination. The target definition, observation window, and prediction date must be consistent to avoid ambiguity and information leakage.

## 6.2 Data Requirements

Potential data categories include:

- Loan characteristics: loan amount, term, interest rate, and product type.

- Repayment history: payment status, days past due, and repayment consistency.

- Affordability indicators: verified income and existing debt obligations, where lawful and appropriate.

- Account information: account age and relevant historical activity.

- Economic context: approved macroeconomic indicators aligned to the observation date.

Only data that are authorized, relevant, sufficiently reliable, and appropriate for the intended purpose should be used. Sensitive attributes and proxy variables require careful legal and fairness review.

## 6.3 Analytical Workflow

- Analytics Level	Example Method	Example Question	Deliverable

- Descriptive	Aggregation, summary statistics, visualization	What are the historical delinquency levels?	Credit portfolio dashboard

- Diagnostic	Segmentation, correlation analysis, statistical tests	Which factors are associated with delinquency?	Diagnostic analysis report

- Predictive	Logistic Regression, Random Forest, gradient boosting	What is the estimated probability of the defined credit outcome?	Validated credit-risk model

- Prescriptive	Scenario analysis, cost-sensitive thresholds, policy rules	Which cases need verification or manual review?	Decision-support recommendation

## 6.4 Model Evaluation

Credit-risk models should not be evaluated using accuracy alone, particularly when the target classes are imbalanced. The project should consider:

- Precision: among cases predicted as positive, how many are actually positive?

- Recall: among actual positive cases, how many did the model identify?

- F1-score: the harmonic mean of precision and recall.

- ROC-AUC: the model's ability to rank positive cases above negative cases across thresholds.

- PR-AUC: a useful additional measure when the positive class is relatively rare.

- Calibration: whether predicted probabilities correspond to observed outcome frequencies.

- Stability and subgroup checks: whether performance changes across time periods or relevant groups.

The choice of a decision threshold should reflect validated evidence, business costs, policy constraints, and human oversight. A model score should not automatically determine a person's access to credit.

## 7. Technology Stack and Implementation Environment

A practical implementation can use an accessible Python ecosystem. Tool selection should match the institution's infrastructure, security requirements, and the size of the project.

- Functional Layer	Recommended Tools	Purpose

- Data acquisition	Approved databases, CSV files, secure APIs, Python connectors	Retrieve authorized financial data

- Data processing	Python, Pandas, NumPy	Clean, transform, and prepare data

- Statistical analysis	SciPy, Statsmodels	Statistical testing and time-series or explanatory analysis

- Machine learning	Scikit-learn; optional XGBoost where permitted	Train and evaluate predictive models

- Visualization	Matplotlib, Seaborn, Plotly	Explore patterns and communicate results

- Application / dashboard	Streamlit, Power BI, or an approved internal application	Present analysis and decision support

- Collaboration and version control	Git, GitHub or an institution-approved repository	Track code, changes, and project contributions

- Experiment and model tracking	MLflow or structured experiment logs	Record parameters, metrics, and model versions
Documentation	Markdown, notebooks, model cards, data dictionaries	Make the workflow understandable and reproducible

For sensitive financial information, teams should use approved environments, least-privilege access, secure storage, and de-identified or synthetic data for classroom demonstrations where possible.

## 8. Governance, Risk, and Responsible Analytics

Financial analytics can influence decisions that materially affect individuals and organizations. Governance must therefore be built into the project lifecycle.

## 8.1 Data Governance

- Document data ownership, source, purpose, and permitted use.

- Apply access controls and secure storage.

- Minimize personal data and use de-identification where appropriate.

- Record data-quality limitations and transformations.

- Define retention and deletion procedures according to applicable requirements.

## 8.2 Model Governance

- Keep a record of model versions, training data, features, and evaluation results.

- Prevent target leakage and inappropriate use of future information.

- Validate models on data not used for training or tuning.

- Monitor calibration, drift, and performance after deployment.

- Document intended use, prohibited uses, assumptions, and limitations.

## 8.3 Fairness and Human Oversight

- Assess whether data or model behavior may create unjustified disparities.

- Review the use of sensitive attributes and potential proxy variables.

- Provide understandable reasons or explanations appropriate to the model and use case.

- Maintain human review for consequential decisions.

- Provide mechanisms for correction, appeal, and escalation where applicable.

- Follow relevant local laws, regulations, and institutional policies.

## 9. Implementation Roadmap

The framework can be implemented through a staged project plan. The schedule below is an illustrative 12-week plan and can be adjusted to the scope and academic calendar.

Phase	Weeks	Main Activities	Milestone

Initiation and business understanding	1–2	Define stakeholders, problem, target, scope, and success criteria	Approved project charter

Data acquisition and understanding	3–4	Identify sources, obtain access, profile data, and assess quality	Data understanding report

Descriptive and diagnostic analytics	5–6	Develop KPIs, visualizations, segmentation, and diagnostic analysis	Exploratory and diagnostic report

Predictive modeling	7–9	Engineer features, train candidate models, validate, and compare	Model evaluation report

Prescriptive design and deployment	10–11	Define decision-support logic, build dashboard or prototype, document controls	Working prototype

Customer acceptance and review	12	Demonstrate solution, gather feedback, document limitations and next steps	Acceptance and final report

## 10. Expected Outcomes and Business Value

When implemented with appropriate data, governance, and validation, the integrated framework can provide several benefits:

1. Better visibility: descriptive analytics makes historical financial performance easier to understand.

2. Stronger investigation: diagnostic analysis helps teams investigate patterns and possible contributing factors.

3. Evidence-based estimation: predictive models provide estimates that can support planning and review.

4. More structured decisions: prescriptive analysis compares actions against defined objectives and constraints.

5. Repeatable delivery: TDSP encourages clear roles, documentation, reproducibility, and stakeholder review.

6. Continuous improvement: monitoring and feedback help identify when data, models, or business requirements change.

These benefits are potential outcomes, not guaranteed results. They depend on data quality, model validity, governance, implementation, and actual user adoption.

## 11. Limitations and Future Development

The framework does not remove uncertainty from financial decisions. Historical data may not represent future economic conditions, labels may contain errors, and relationships may change over time. Predictive performance can deteriorate when customer behavior, policy, or market conditions shift.

Future development may include:

- Time-aware model validation and ongoing drift monitoring.

- Explainability methods suited to the selected model.

- Probability calibration and cost-sensitive evaluation.

- Scenario analysis under different economic conditions.

- More formal model-risk management and independent validation.

- Integration with approved financial data platforms and secure deployment environments.

## 12. Conclusion

The integration of Gartner's Analytics Ascendancy Model and Microsoft's Team Data Science Process provides a practical structure for developing financial analytics solutions from business questions to operational decision support. Gartner clarifies the progression from understanding what happened to deciding what action may be appropriate. TDSP organizes the work required to acquire data, build and validate models, deploy solutions, and obtain stakeholder acceptance.

Using the Input → Processing → Output structure makes the flow of information visible and traceable. In the credit-risk example, historical loan information supports descriptive and diagnostic analysis, prepared data supports predictive modeling, and validated predictions can inform controlled prescriptive decision support. With strong data governance, model validation, fairness review, and human oversight, the framework can support responsible and reproducible financial data analytics.
References

1. Gartner. Analytics and Business Intelligence — Gartner's published material on analytics capabilities and maturity. Consult the relevant Gartner source available through the institution's library for the exact model terminology and citation details.

2. Microsoft. Team Data Science Process (TDSP). https://learn.microsoft.com/en-us/azure/architecture/data-science-process/overview

3. Microsoft. Team Data Science Process lifecycle. https://learn.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle4. Scikit-learn. User Guide. https://scikit-learn.org/stable/user_guide.html

5. National Institute of Standards and Technology (NIST). AI Risk Management Framework. https://www.nist.gov/itl/ai-risk-management-framework
