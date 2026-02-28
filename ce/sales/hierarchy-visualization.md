---
title: Overview of visual hierarchies
description: Learn about the visual hierarchy feature and its benefits.
ms.topic: overview
author: udaykirang
ms.author: udag
ms.reviewer: udag
ms.collection: get-started
ms.date: 02/03/2026
ms.custom: bap-template 
---

# Overview of visual hierarchies

Your organization can now see and work with customers data in a visual hierarchical layout, providing instant visibility across related data. Visual hierarchies can visually display standard and custom tables of data, and a wide array of data relationships.  

- Admins design and publish hierarchies for the organization in the hierarchy designer.
- Users can view and edit records without having to leave the hierarchy, allowing the hierarchy to be used as a primary workspace.  
- Users can easily navigate and change the hierarchy layout to suit their preferences.  

Watch this video for a quick overview of visual hierarchy:  

> [!VIDEO https://go.microsoft.com/fwlink/?linkid=2345010]

## Types of hierarchies

Visual hierarchies are flexible, allowing you to display data from a single table, multiple tables, or a mix of both.

### Single table

Hierarchies can show related data that all comes from a single table, such as hierarchy of accounts that shows a target account, and all the child accounts under it.

- The key to a creating a single table hierarchy is to add the table once in the designer, and to enable the **Expand all levels** setting for the table which tells the hierarchy to display not just the target account, but all the child accounts under the target record.
  
- When you enable **Expand all levels**, you also need to specify the relationship that defines the parent-child relationship for records in the table. In the standard Account table in Dataverse, this relationship is called 'parentaccountid'.
    :::image type="content" source="media/hierarchy-visualization-example.png" alt-text="Screenshot of a visual hierarchy.":::
  
- After selecting a form to use for the tiles, and a form to use for the detail view when a tile is selected, you can save the hierarchy and click Preview.
    :::image type="content" source="media/hierarchy-visualization-example-user-view.png" alt-text="Screenshot of a visual hierarchy in user view.":::  


### Multi-table

Multi-table hierarchies display related data from multiple tables. For example, you can design a hierarchy that shows a target account with related opportunities and contacts as illustrated below. In this scenario, 'Expand all levels' is not selected, and the hierarchy displays opportunties and contacts with a direct link to the single target account.  

- In designer view, admins design a multi-table hierarchy by clicking the plus(+) sign under the first table, and adding related table(s).  
    :::image type="content" source="media/cross-table-hierarchy-visualization-example.png" alt-text="Screenshot of a multi-table hierarchy visualization in the designer with Account, Contact, and Opportunity.":::

- When configuring a child table, you can add the same table more than once. In this example, we have added the opportunity table twice, and for the 'View', selected the sytem views 'Open opportunities' for one node, and 'Closed opportuntites' for the other node.  Changing the display name and color for each further helps visual distinguish the children in this multi-table hierarchy.

- In the user view, the hierarchy shows the account and its related contacts, open opportunities, and closed opportunities.  
    :::image type="content" source="media/cross-table-hierarchy-visualization-example-user-view.png" alt-text="Screenshot of a multi-table hierarchy visualization in user view with Account, Contact, and Opportunity.":::

### Hybrid  

In a multi-table hierarchy, any table with self-referential data can be configured to show all levels. This allows for interesting scenarios such as a showing contacts with child contacts in the above example.  

## Key capabilities of visual hierarchy  

The visual hierarchy feature includes the following key capabilities:

- **Customize tiles**: Admins customize hierarchy tiles choosing what fields to display on a tile, if descriptive labels are shown, if a picture should be shown, and the size and color of tiles.  
- **Drill down**: Navigate through different levels of hierarchical data. You can expand and collapse branches, zoom in and out, and switch between vertical and horizontal layouts to get a clear view of the data structure.
- **Quick actions**: Users can take quick actions on a tile to add a record or associate an existing record, or jump to the full screen details.  
- **Fully editable details pane**: Select a tile to display the side pane that provides full capability to view and edit details for the record. Easily expand the side pane to full screen. The following screenshot shows an example of the details pane for a contact record.  
    :::image type="content" source="media/hierarchy-visualization-details-pane.png" alt-text="Screenshot of the details pane for an account record in visual hierarchy.":::

## Getting started with visual hierarchy

To get started with visual hierarchy, see: [Design and publish hierarchies](create-activate-hierarchy-visualizations.md).  
