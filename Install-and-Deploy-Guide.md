# Installation

To install:

1. Open your preferred command prompt 
2. After using "cd" to enter your desired directory in the prompt, enter "git clone https://github.com/RuralBrick/hagglehaul.git"
> Note that you can get the shown link by click on the green "<> Code" dropdown on this Github page's "Code" section and copying the link presented.
3. After the clone is finished, enter the necessary project directory using "cd hagglehaul" and "cd hagglehaul.client"
4. Enter the command "npm install"

This should complete installation.

# Deployment

To deploy, continuing directly from installation:
1. Enter the command "cd .." to navigate back to the project's main directory
2. Run the commands "dotnet restore", "dotnet build", and "dotnet run --no-build --launch-profile https" in sequence.
3. Open your preferred web browser and visit "https://localhost:5173/". This is your deployed version of the project.

This should complete deployment.