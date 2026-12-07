---
title: Buying group stages
description: Learn how buying group stages work in Adobe [!DNL Journey Optimizer B2B Edition], from reviewing and configuring a stage model to using stages in account journeys.
feature: Buying Groups
role: User
level: Beginner
doc-type: Feature Video
duration: 569
last-substantial-update: 2026-12-07
jira: KT-17438
exl-id: 413980c6-9705-4bc6-a0f1-61605719db37
---
# Buying group stages

Learn how buying group stages track progress toward a purchase in [!DNL Adobe Journey Optimizer B2B Edition]. A stage describes where a group is in its decision-making process, not how many roles are filled. A complete buying group can still be early in its decision.

This tutorial is for marketers who want to align a shared lifecycle with sales and use buying group progression to guide account journeys.

>[!VIDEO](https://video.tv.adobe.com/v/3509253/?learn=on&enablevpops)

>[!NOTE]
>
>The video reviews an existing live model and uses documentation screenshots to explain setup and stage-specific journey configurations. It does not publish a model or demonstrate an actual stage change.

Included in this video:

* Open the **Stages** tab in the Buying Groups workspace and review a live model.
* Plan the lifecycle with marketing and sales, then create a draft model with stage names and descriptions. Only one stage model is supported.
* Designate one or more entry point stages, one success stage, and optional failure stages. Entry points allow a group to enter from a blank state.
* Define **Allowed transit to** rules for each non-destination stage. Transitions can branch, and a failure stage can optionally have a reactivation path. The stage list order controls display, not progression.
* Review the transition table, resolve validation errors, and confirm publishing to make the model live.
* Associate the live model with a solution interest. If **Update existing buying groups** is enabled, existing groups are updated through the 24-hour sync cycle, not immediately.
* Route accounts with **Has Buying Group**, or people with **Member of Buying Group**, using the associated solution interest and a **Buying group stage** constraint.
* Use the **Update Buying Group Stage** account action to request a permitted transition. The linked model does not apply a move that it does not allow.
* Use the **Change in Buying Group Stage** account event to respond to progression, with **New Stage**, **Previous Stage**, or **Date of Activity** constraints as needed.
* Verify the resulting condition, action, or event definition in the node properties before using the journey.

>[!IMPORTANT]
>
>Saved stages cannot be removed, and published models are read-only. Review the lifecycle and allowed transitions before publishing. Do not rely on deleting a model as a recovery strategy; confirm the current restrictions before making irreversible changes.

In the journey examples, a split condition for **Luma Secure** at **Purchase** routes qualifying accounts or buying group members; it does not change their stage. Selecting only the solution interest does not make a split stage-based.

The event example specifies _Luma Secure_ and _Previous Stage: Awareness_, but does not show a _New Stage_ constraint. It is not limited to an Awareness-to-Intent transition. Add only the constraints your scenario requires, and do not copy an expired demonstration date.

For more information, see [_Buying group stages_](https://experienceleague.adobe.com/en/docs/journey-optimizer-b2b/user/accounts/buying-groups/buying-group-stages) in the user guide.
