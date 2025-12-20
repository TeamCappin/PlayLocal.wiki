# **Diversity, Equity, and Inclusion Statement**

## **1. Acknowledging Systemic Bias in Data Selection**

The core function of this project is to aggregate public permit data from a specific list of municipalities defined by stakeholder objectives. This act of selection is the primary vector through which our project interacts with issues of equity.

View all risks in the [Risk Register](Risks-and-Mitigation).

The choice to include certain municipalities while omitting others inherently creates a new, derivative dataset that reflects a specific business focus. This can amplify existing socio-economic disparities. For example, a focus on commercially active municipalities may result in the underrepresentation of data from less developed communities, rendering their development activities less visible in the final aggregated dataset. This is an unavoidable consequence of the project's strategic goals and a direct manifestation of **R-11 (Market Distortion)**.

## **2. Commitment to Technical Neutrality and Delineation of Responsibility**

Our technical commitment is to ensure the unbiased processing of all data *within the selected scope*. We delineate our responsibilities as follows to clarify the sources of potential bias:

*   **Inter-Municipality Selection (Stakeholder-Driven)**: The decision of which municipalities to include in the dataset is a business-level strategy determined solely by the stakeholder. This selection process is the source of the systemic bias described above. Our role as developers is to execute this selection, not to define it. The ethical implications of this selection are the responsibility of the stakeholder.

*   **Intra-Municipality Processing (Comprehensive and Neutral)**: For any selected municipality, our policy is to process *all* available and relevant public permit data. The system is designed to be a comprehensive and neutral mirror of the public record. Any demographic, economic, or geographic bias present *within* a municipality's source data is a reflection of that municipality's public records, not a bias introduced by our processing. Our commitment is to ensure the fidelity of that reflection, which is a direct mitigation against introducing new technical errors that could lead to **R-03 (Data Integrity and Decisioning Failure)**.

## **3. Transparency of Geographic Coverage**

The risk of non-transparent selection bias is mitigated by the stakeholder's existing operational systems. The stakeholder's business portal already visualizes the geographic locations of all projects derived from this data. This existing functionality serves as the active control for ensuring transparency of the dataset's geographic scope and focus, fulfilling a key recommendation for the ethical management of **R-11**. 