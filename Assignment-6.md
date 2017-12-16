## Problem statement
* Executing a workflow of experiments using CWL

## What I did?
* Analyzed feasibility of using CWL to represent Airavata workflows by executing test workflows
* Developed a [Python script](https://github.com/saurabhagrawal0412/airavata-jupyter-notebook-client/blob/create_experiment/api.py) to launch an Airavata experiment
* Developed a [CWL script](https://github.com/saurabhagrawal0412/airavata-jupyter-notebook-client/blob/create_experiment/workflow-tool.cwl) that executes a workflow of experiments by repeatedly calling the above Python script

## Evaluations and recommendations
* CWL can represent Airavata workflows
