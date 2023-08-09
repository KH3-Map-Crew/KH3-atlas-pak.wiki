## Setup into your TresGame
This process should be as simple as copying the contents of the `projectAssets` folder into your `contents` folder in your TresGame project.

**DO NOT MODIFY THESE ASSETS!** This is simply for compatibility between different map mods.

## Updating AtlasPak to support your maps

Add your map fields by pulling down this repo, creating a new branch, modifying the data tables to include your map (do not remove any other entries without permission), and create a pull request for your changes to be reviewed, merged, and uploaded in a new version of AtlasPak.

### TODO: Link pages covering different relevant data tables

### Creating a pull request

### TODO: Consider adding conditions for merging user submitted entries. Want to avoid dead Atlas entries for maps that might never get released.

Now that you have created a branch and updated the relevant assets for your map. [Navigate to the pull request tab on the repository's github page.](https://github.com/KH3-Map-Crew/KH3-atlas-pak/pulls)

Click on the green `New Pull Request` button. Point the `Compare` drop down to your branch.

![](https://imgur.com/nsLCzKF.png)

Click on the green `Create Pull Request` button.

Add a descriptive name to your pull request and click the green `Create Pull Request` button.

The organizers of the repository will vet your changes and approve or request changes.

Once your pull request has been approved, you can click on the `squash and merge pull request` button at the bottom of the page.

## Uploading your map:

Now that AtlasPak has been updated to support your map, when you upload your map to nexus, be sure to do the following:

- Link AtlasPak as a dependency on nexus
- ***DO NOT COOK ATLASPAK ASSETS IN YOUR TRES-GAME***
- Can exclude by going to edit -> project settings -> project -> packaging -> directories to never cook and add the following:
  - `System/TresAreaNameTable`
  - `System/TresMapNameTable`
  - `UI/Data/AreaSelectData`
  - `UI/Data/SaveMenuFaceIcon`
  - `UI/Data/WorldIconName`
  - `Load/Tres/**`
  - `Mods/AtlasPak/**`

![](https://imgur.com/D6HfUfV.png)
![](https://imgur.com/hOpckDi.png)