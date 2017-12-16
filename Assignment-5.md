[Jira](https://issues.apache.org/jira/browse/AIRAVATA-2555)

## Problem statement
* Evaluating CWL
* Understanding how Airavata workflows used to work
* Understanding CWL syntax

## Evaluation and Recommendations
### Observations about CWL
* Common Workflow Language (CWL) is an open specification for representing workflows
* It is slowly picking up as a standard among the scientific community for sharing workflows

### How Airavata workflows used to work [Jira comment](https://issues.apache.org/jira/browse/AIRAVATA-2555?focusedCommentId=16216198&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-16216198)?
* Thus, we represent workflows using a DAG of tasks
* We used XWF (Xbaya Workflow Language) files to represent an Airavata workflow
* These files were created by the Xbaya GUI integrated into Airavata
* Registry stores details about the workflow tasks

### Observations about CWL syntax
* CWL provides a rich vocabulary for representing different aspects of a workflow like different datatypes for input & output, file handling, environment variables, expressions, etc
