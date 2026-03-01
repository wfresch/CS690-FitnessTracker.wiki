This document describes how to replicate the development environment for this project.

### SDK & Tools
* Install .NET SDK Version 10 from the official page [.NET SDK](http://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your Linux distro.
* Install Git from the official page [GIT](https://git-scm.com/) or through packages in your linux distro.

### Clone the repository for local development
* Run the following command to clone this repository locally:
  * `git clone https://github.com/wfresch/CS690-FitnessTracker`

### Testing
* CD into the solution folder
  * `cd CS690-FitnessTracker`
* Run the test command
  * `dotnet test`
If you can see the tests passing, you have successfully setup the development environment.

### Running
1. Navigate to the project directory
1. Change directory to solution: `cd CS690-FitnessTracker`
1. Change directory to project: `cd FitnessTracker`
1. Run the project: `dotnet run`

### Development
The repository is protected in the sense that developers cannot directly commit to the repository. Please follow these steps to contribute to the project:
1. Create a branch
1. Make your changes
1. Test locally and verify that your tests pass
1. Commit/push your branch
1. Create a pull-request

### Making a Release
* Inside the solution directory:
  * `dotnet publish`
  * Copy/paste text files to the publish folder noted in the output of the command
  * `zip -r FitnessTrackerProject.zip *` to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes