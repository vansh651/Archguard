# Archguard
Here is a step-by-step guide on how to run ArchGuard to analyze any external project link (like a GitHub repository):

Step 1: Clone the Target Project
ArchGuard analyzes local files, so you first need to download the code of the project you want to check by cloning its repository link.

Open your terminal (or PowerShell) and run:

bash


# Replace <project_link> with the actual GitHub/GitLab URL
git clone <project_link>
# Navigate into the cloned project directory
cd <project_folder_name>
Step 2: Install ArchGuard
If you haven't installed ArchGuard on your machine yet, you can install it globally via pip. (The [all] tag installs the ML layers required for semantic drift and duplication checks).

bash


pip install archguard[all]
(Note: If you are running ArchGuard from its source code in your workspace instead of installing it globally, you would navigate to your ArchGuard directory, run poetry install, and then prefix the commands below with poetry run or activate the virtual environment).

Step 3: Initialize ArchGuard
Once you are inside the target project's directory, initialize ArchGuard. This command will auto-detect the project's architecture and create a base .archguard.yml configuration file.

bash


archguard init
(During initialization, you may be prompted to select a configuration profile like strict, lenient, or ci).

Step 4: Run the Analysis
Now you can analyze the project for architectural drift, import boundary violations, and coupling degradation:

bash


archguard analyze
This will output a rich terminal report detailing the project's health score, a grade, and any violations found.

Step 5: Generate an Interactive Report (Optional)
If you want a more visual breakdown of the project's architecture, including dependency graphs and health trends, you can generate a standalone HTML dashboard:

bash


archguard report --output dashboard.html --open
Example Workflow: If you wanted to analyze a project located at https://github.com/psf/requests:

bash


git clone https://github.com/psf/requests
cd requests
archguard init
archguard analyze
