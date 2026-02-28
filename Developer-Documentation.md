This document describes how to replicate the development environment for this project.

### SDK & Tools
* Install .NET SDK Version 8 from the official page [.NET SDK](http://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your Linux distro.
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
* Navigate to the project directory
  * Change directory to solution: `cd CS690-FitnessTracker`
  * Change directory to project: `cd FitnessTracker`
  * Run the project: `dotnet run`