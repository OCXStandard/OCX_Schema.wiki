To describe the issue, click on the newly created issue in the Project [list](https://github.com/orgs/OCXStandard/projects/1/views/1) or [board](https://github.com/orgs/OCXStandard/projects/1/views/2) view. Click the Edit button to enter edit mode:
![image](https://github.com/OCXStandard/.github/blob/main/Issue_documentation.png)

The Issue is described in the [Markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax). Basic Markdown features such as Headings, Links, and Lists are easily inserted using the editor toolbars. You can switch to **Preview** to inspect the rendered result. In the right sidebar, it is possible to assign team members (Assignees). More than one member can be assigned. The Issue creator shall always be an Assignee. As the final task, convert to **Issue** in the right sidebar.

[This is an example](https://github.com/orgs/OCXStandard/projects/1?pane=issue&itemId=14588757) of how an issue can be documented.

When the Issue has been registered, assign a Label to the issue from the sidebar:
![image](https://github.com/OCXStandard/.github/blob/main/sidebar.png)
![image](https://github.com/OCXStandard/.github/blob/main/labels.png)

## Issue Template
A Markdown template is provided to help document issues in a standardised way. Copy the template Markdown by clicking the copy symbol in the upper right corner of the code template below. This will copy the template code to the clipboard and you can directly paste it into the editor.

```
## Motivation
Give a short description of the motivation for the issue. Is this a bug or a feature request?
## Referenced schema entities
Reference the OCX schema entities the Issue is addressing, also valid for new features which may depend on existing entities.
## Illustrations
Illustrations are more descriptive than text, include them if possible.
## XML code
If possible, include an XSD XML snippet to illustrate a proposed solution or to identify a problem.
```

``` xsd
Example XML snippet

<xs:element name="DistanceTolerance" type="ocx:Quantity_T">
   <xs:annotation>
	<xs:documentation>Absolute tolerance measure used by the exporting application when defining geometry.</xs:documentation>
   </xs:annotation>
</xs:element>

```