---
audience: end-user
title: Use the Enrichment workflow activity
description: Learn how to use the Enrichment workflow activity
exl-id: 02f30090-231f-4880-8cf7-77d57751e824
TQID: 'https://experienceleague.adobe.com/yYV7iC9u6wWwpJMEUUlwGRAPsuDiZkPvLD-cmw4IPf4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Enrichment {#enrichment}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn3"
>title="External database enrichment"
>abstract="You can now enrich data from an external database in the Enrichment or Build audience activity."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html" text="See release notes"

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment"
>title="Enrichment activity"
>abstract="The **Enrichment** activity allows you to enhance the targeted data with additional information from the database. It is commonly used in a workflow after segmentation activities."

The **Enrichment** activity is a **Targeting** activity. It enhances the targeted data with additional information from the database. It is commonly used in a workflow after segmentation activities.

>[!NOTE]
>
>The **Build audience** activity (query type) also supports **enrichment data**. See [Learn more](build-audience.md#build-audience-configuration).

Enrichment data can come from either:

* **The same work table** as the one targeted in your workflow:
    * Target a group of customers and add the "Birth date" field to the current work table.

* **Another work table**:
    * Target a group of customers and add the "Amount" and "Type of product" fields from the "Purchase" table.

* **An external database**: add fields from a table stored in an external database. [Learn more](#external-data).

Once the enrichment data is added to the workflow, it can be used in subsequent activities to segment customers into distinct groups based on their behaviors, preferences, and needs. It can also be used to create personalized marketing messages and campaigns that resonate with your target audience.

For example, you can add information related to customers' purchases to the workflow table and use this data to personalize emails with their latest purchase or the amount spent on these purchases.

## Add an Enrichment activity {#enrichment-configuration}

Follow these steps to configure the **Enrichment** activity:

1. Add activities such as **Build audience** and **Combine** activities.
1. Add an **Enrichment** activity.
1. If multiple transitions are configured in your workflow, use the **[!UICONTROL Primary set]** field to define which transition should be used as the primary set for enrichment.

## Add enrichment data {#enrichment-add}

>[!CONTEXTUALHELP]
>id="acw_targetdata_personalization_enrichmentdata"
>title="Enrichment data"
>abstract="Select the data to use to enrich your workflow. You can select two types of enrichment data: a single enrichment attribute from the target dimension, or a collection link, which is a link with a 1-N cardinality between tables."

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_data"
>title="Enrichment activity"
>abstract="Once enrichment data is added to the workflow, it can be used in subsequent activities to segment customers into distinct groups based on their behaviors, preferences, and needs, or to create personalized marketing messages and campaigns that resonate with your target audience."

The **Enrichment data** section is available in the **Enrichment** and **Build audience** (query type) activities. It lets you enhance the targeted data with additional information from the database, for example contract references or newsletter subscriptions. That data is stored with the audience in the workflow **worktable** and is available to activities that follow. You can add single enrichment attributes, collection links, or expressions and access advanced options.

Click **Add enrichment data** and select the attribute to use for enrichment. [Learn how to select attributes and add them to favorites](../../get-started/attributes.md).

You can select two types of enrichment data: a single enrichment attribute from the target dimension or a collection link. Each type is detailed in the examples below:

* [Single enrichment attribute](#single-attribute)
* [Collection link](#collection-link)

>[!NOTE]
>
>The **Edit expression button** in the attribute selection screen allows you to build advanced expressions to select the attribute. [Learn how to work with the expression editor](../../query/expression-editor.md).

![Screenshot showing the enrichment data selection screen](../assets/workflow-enrichment1.png)

After adding at least one enrichment attribute, click **[!UICONTROL Advanced parameters]** to configure how enrichment data is built, including grouping, deduplication, primary-key handling, and inbound event data. These options mirror the Client Console and are intended for advanced workflow scenarios.

![Screenshot showing the enrichment advanced parameters](../assets/workflow-query-advanced-parameters.png)

>[!NOTE]
>
>The available options differ between the **Build audience** and **Enrichment** activities.

The following options are available for each activity:

+++ Build audience activity (query type)

* **[!UICONTROL Keep all additional data from the main set]**: Keeps additional columns from the main inbound set in the output transition.
* **[!UICONTROL Group data by targeting dimension element]**: Groups the result so each targeted record appears only once.
* **[!UICONTROL Remove duplicate rows (DISTINCT)]**: Removes duplicate rows from the result set.
* **[!UICONTROL Disable automatic adding of the primary keys of the targeting dimension]**: Prevents the activity from automatically adding targeting dimension primary keys to the result.
* **[!UICONTROL Disable automatic filtering of 0 ID records]**: Keeps records whose identifier value is 0 instead of filtering them out automatically.
* **[!UICONTROL Use inbound event data]**: Uses data from the inbound transition as the activity's working input.

+++

+++ Enrichment activity

* **[!UICONTROL Group data by targeting dimension element]**: Groups the result so each targeted record appears only once.
* **[!UICONTROL Remove duplicate rows (DISTINCT)]**: Removes duplicate rows from the result set.
* **[!UICONTROL Disable automatic filtering of 0 ID records]**: Keeps records whose identifier value is 0 instead of filtering them out automatically.
* **[!UICONTROL Add an identifier for each line of the result]**: Adds a unique identifier to each output row.

+++

## Create links between tables {#create-links}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_simplejoin"
>title="Link definition"
>abstract="Create a link between the working table data and the Adobe Campaign database. For example, if you load data from a file containing the account number, country, and email of recipients, you must create a link to the country table to update this information in their profiles."

The **[!UICONTROL Link definition]** section allows you to create a link between the working table data and the Adobe Campaign database. For example, if you load data from a file containing the account number, country, and email of recipients, you must create a link to the country table to update this information in their profiles.

There are several types of links available:

* **[!UICONTROL 1 cardinality simple link]**: Each record from the primary set is associated with one and only one record from the linked data.
* **[!UICONTROL 0 or 1 cardinality simple link]**: Each record from the primary set is associated with 0 or 1 record from the linked data, but not more than one.
* **[!UICONTROL N cardinality collection link]**: Each record from the primary set is associated with 0, 1, or more (N) records from the linked data.

To create a link, follow these steps:

1. In the **[!UICONTROL Link definition]** section, click the **[!UICONTROL Add link]** button.

    ![Screenshot showing the link definition section](../assets/workflow-enrichment-link.png)

1. In the **Relation type** drop-down list, choose the type of link you want to create.

1. Identify the target you want to link the primary set to:

    * To link an existing table in the database, choose **[!UICONTROL Database schema]** and select the desired table from the **[!UICONTROL Target schema]** field.
    * To link with data from the input transition, choose **Temporary schema** and select the transition whose data you want to use.

1. Define the reconciliation criteria to match data from the primary set with the linked schema. There are two types of joins available:

    * **Simple join**: Select a specific attribute to match data from the two schemas. Click **Add join** and select the **Source** and **Destination** attributes to use as reconciliation criteria.
    * **Advanced join**: Create a join using advanced conditions. Click **Add join** and click the **Create condition** button to open the query modeler.

A workflow example using links is available in the [Examples](#link-example) section.

## Enrich with external database data {#external-data}

The **Enrichment** and **Build audience** (query type) activities let you add fields from a table stored in an external database, using a **[!UICONTROL Federated Data Access (FDA)]** external account. [Learn how to configure an external account](../../administration/create-external-account.md).

>[!NOTE]
>
>Only a simple join is available to reconcile external database fields. Advanced join conditions are not supported for this type of enrichment.

To add external database fields, follow these steps:

1. In the activity pane's **[!UICONTROL Enrichment data]** section, click **[!UICONTROL Add external database field]**.
1. Select the FDA external account to use, then browse or enter the name of the table you want to use.
1. Select the columns you need and click **Add**.

    ![Screenshot showing the external database button](../assets/workflow-enrichment8.png)

1. In the **[!UICONTROL Reconciliation criteria]** section, define the **[!UICONTROL Source]** attribute and the **[!UICONTROL Destination]** external column to reconcile data. You can add several joins by clicking **[!UICONTROL Add join]**.

1. In the **[!UICONTROL Data collected]** drop-down, choose how matching rows are collected:

    * **[!UICONTROL Collect all rows]**: retrieves every matching row.
    * **[!UICONTROL Limit the number of rows]**: retrieves up to a number of rows that you define. Activate **[!UICONTROL Enable sorting]** to define the order used to decide which rows are kept.
    * **[!UICONTROL Single row (expert)]**: optimizes the query by assuming a single row matches. If this assumption is not correct, the result may be flawed (missing or duplicated data).
    * **[!UICONTROL Aggregate rows]**: use this option when the collected columns already contain aggregated values, such as a count or an average.
    * **[!UICONTROL Merge]**: merges the matching rows into a single result. 

    >[!NOTE]
    >
    >For the **[!UICONTROL Limit the number of rows]** and **[!UICONTROL Merge]**  options, you can activate **[!UICONTROL Enable sorting]** to define the order used to decide which rows are kept or define the merge order.

1. Optionally, click **[!UICONTROL Create filter]** to filter the external data using the query modeler. [Learn how to work with the query modeler](../../query/query-modeler-overview.md).

    ![Screenshot showing the external database configuration](../assets/workflow-enrichment8.png)

The added fields are labeled using the activity name and the table name.

## Data reconciliation {#reconciliation}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_reconciliation"
>title="Reconciliation"
>abstract="The **Enrichment** activity can be used to reconcile data from the the Campaign database schema with data from another schema, or with data coming from a temporary schema such as data uploaded using a Load file activity. This type of link defines a reconciliation towards a unique record. Adobe Campaign creates a link to a target table by adding a foreign key in it for storing a reference to the unique record."

The **Enrichment** activity can be used to reconcile data from the the Campaign database schema with data from another schema, or with data coming from a temporary schema such as data uploaded using a Load file activity. This type of link defines a reconciliation towards a unique record. Adobe Campaign creates a link to a target table by adding a foreign key in it for storing a reference to the unique record.

For example, you can use this option to reconcile a profile's country, specified in an uploaded file, with one of the countries available in the dedicated table of the Campaign database. 

Follow the steps to configure an **Enrichment** activity with a reconciliation link: 

1. Click the **Add link** button in the **Reconciliation** section.
1. Identify the data you want to create a reconciliation link with.

    * To create a reconciliation link with data from the Campaign database, select **Database schema** and choose the schema where the target is stored. 
    * To create a reconciliation link with data coming from the input transition, select **Temporary schema** and choose the workflow transition where the target data is stored. 

1. The **Label** and **Name** fields are automatically populated based on the selected target schema. You can change their values if necessary.

1. In the **Reconciliation criteria** section, specify how you want to reconcile data from the source and destination tables:

    * **Simple join**: Reconcile a specific field from the source table with another field in the destination table. To do this, click the **Add join** button and specify the **Source** and **Destination** fields to use for the reconciliation.

        >[!NOTE]
        >
        >You can use one or more **Simple join** criteria, in which case they must all be verified so that the data can be linked together.

    * **Advanced join**: Use the query modeler to configure the reconciliation criteria. To do this, click the **Create condition** button then define your reconciliation criteria by building your own rule using AND and OR operations.

The example below shows a workflow configured to create a link between the Adobe Campaign database recipients table and a temporary table generated a **Load file** activity. In this example, the Enrichment activity reconciliates both tables using the email address as reconciliation criteria.

![](../assets/enrichment-reconciliation.png)

## Add offers {#add-offers}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_offer_proposition"
>title="Offer proposition"
>abstract="The Enrichment activity allows you to add offers for each profile."

The **[!UICONTROL Enrichment]** activity allows you to add offers for each profile.

To do so, follow the steps to configure an **[!UICONTROL Enrichment]** activity with an offer: 

1. In the **[!UICONTROL Enrichment]** activity, at the **[!UICONTROL Offer proposition]** section, click on the **[!UICONTROL Add offer]** button

    ![](../assets/enrichment-addoffer.png)

1. You have two choices for the offer selection :

    * **[!UICONTROL Search for the best offer in category]** : check this option and specify the offer engine call parameters (offer space, category or theme(s), contact date, number of offers to keep). The engine will calculate the best offer(s) to add according to these parameters. We recommend completing either the Category or the Theme field, rather than both at the same time.

        ![](../assets/enrichment-bestoffer.png)

    * **[!UICONTROL A predefined offer]** : check this option and specify an offer space, a specific offer, and a contact date to directly configure the offer that you would like to add, without calling the offer engine.

        ![](../assets/enrichment-predefinedoffer.png)

1. After selecting your offer, click on **[!UICONTROL Confirm]** button.

You can now use the offer in the delivery activity.

### Using the offers from Enrichment activity

Within a workflow, if you want to use the offers you get from an enrichment activity in your delivery, follow the steps below:

1. Open the delivery activity and go in the content edition. Click on **[!UICONTROL Offers settings]** button and select in the drop-down list the **[!UICONTROL Offers space]** corresponding to your offer. 
If you want to to view only offers from the enrichment activity, set the number of **[!UICONTROL Propositions]** to 0, and save the modifications.

    ![](../assets/offers-settings.png) 

1. In the email designer, when adding a personalization with offers, click on the **[!UICONTROL Propositions]** icon, it will display the offer(s) you get from the **[!UICONTROL Enrichment]** activity. Open the offer you want to choose by clicking on it.

    ![](../assets/offers-propositions.png) 

    Go in **[!UICONTROL Rendering functions]** and choose **[!UICONTROL HTML rendering]** or **[!UICONTROL Text rendering]** according to your needs.

    ![](../assets/offers-rendering.png) 

>[!NOTE]
>
>If you choose to have more than one offer in the **[!UICONTROL Enrichment]** activity at the **[!UICONTROL Number of offers to keep]** option, all the offers are displayed when clicking on the **[!UICONTROL Propositions]** icon.

## Examples {#example}

### Single enrichment attribute {#single-attribute}

Here, we are just adding a single enrichment attribute, for example, the date of birth. Follow these steps:

1. Click inside the **Attribute** field.
1. Select a simple field from the targeting dimension, the date of birth in our example. 
1. Click **Confirm**.

![](../assets/workflow-enrichment2.png)

### Collection link {#collection-link}

In this more complex use case, we will select a collection link which is a link with a 1-N cardinality between tables. Let's retrieve the three latest purchases that are less than 100$. For this you need to define:

* an enrichment attribute: the **Price** field
* the number of lines to retrieve: 3
* a filter: filter out items that are greater than 100$
* a sorting: descending sorting on the **Order date** field. 

#### Add the attribute {#add-attribute}

This is where you select the collection link to use as enrichment data.

1. Click inside the **Attribute** field.
1. Click **Display advanced attributes**.
1. Select the **Price** field from the **Purchases** table. 

<!-- ![](../assets/workflow-enrichment3.png) -->

#### Define the collection settings{#collection-settings}

Then, define how the data is collected and the number of records to retrieve.

1. Select **Collect data** in the **Select how the data is collected** drop-down.
1. Type "3" in the **Lines to retrieve (Columns to create)** field. 

![](../assets/workflow-enrichment4bis.png)

If you want, for example, to get the average amount of purchases for a customer, select **Aggregated data** instead, and select **Average** in the **Aggregate function** drop-down.

Use the **Label** and **Alias** fields of your attribute in order to make it more understandable as shown below.

![](../assets/workflow-enrichment5bis.png)

#### Define the filters{#collection-filters}

Here, we define the maximum value for the enrichment attribute. We filter out items that are greater than 100$. [Learn how to work with the query modeler](../../query/query-modeler-overview.md)

1. Click **Create filters**.
1. Add the two following filters: **Price** exists AND **Price** is less than 100. The first one filters NULL values as they would appear as the greatest value.
1. Click **Confirm**.

![](../assets/workflow-enrichment6bis.png)

#### Define the sorting{#collection-sorting}

We now need to apply sorting in order to retrieve the three **latest** purchases.

1. Activate the **Enable sorting** option.
1. Click inside the **Attribute** field.
1. Select the **Order date** field.
1. Click **Confirm**. 
1. Select **Descending** from the **Sort** drop-down.

![](../assets/workflow-enrichment7bis.png)

### Enrichment with linked data {#link-example}

The example below shows a workflow configured to create a link between two transitions. The first transitions targets profile data using a **Query** activity, while the second transition includes purchase data stored into a file loaded through a Load file activity.

![](../assets/enrichment-uc-link.png)

* The first **Enrichment** activity links the primary set (data from the **Query** activity) with the schema from the **Load file** activity. This allows us to match each profile targeted by the query with the corresponding purchase data.

    ![](../assets/enrichment-uc-link-purchases.png)

* A second **Enrichment** activity is added in order to enrich data from the workflow table with the purchase data coming from the **Load file** activity. This allows us to use those data in further activities, for example, to personalize messages sent to the customers with information on their purchase.

    ![](../assets/enrichment-uc-link-data.png)
 