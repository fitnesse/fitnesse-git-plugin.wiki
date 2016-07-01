# Installation steps

## Preparation steps
1. Ensure `plugins` directory exists next to `FitNesseRoot` directory
1. Ensure `plugins.properties` exists in directory with `fitnesse[-standalone].jar`
1. Make `FitnesseRoot` directory managed by git (via something like `git init`)

1. Download `fitnesse-git-plugin-x.x.x-all.jar`
1. Copy or move `fitnesse-git-plugin-x.x.x-all.jar` into plugins directory
1. Add the following lines to `plugins.properties`
    
     VersionsController=fitnesse.wiki.fs.GitFileVersionsController  
     RecentChanges=fitnesse.wiki.fs.GitFileVersionsController  
