# Summary of release.yml

Actions used:
- https://github.com/marketplace/actions/zip-release
- https://github.com/marketplace/actions/gh-release#inputs


### Packaging the source:
I was having trouble getting the desired folder structure for the plugin:  
- `bad.multiplayer-vX.Y.Z/addons/bad.multiplayer/<source>`

In order to get this structure, I used the following to create a temp path:  
- Create a temp directory `bad.multiplayer-vX.Y.Z/addons`
- Copy over the contents of the actual `addons` to this temp directory
- Running the zip action (using `zip-release`) outputs the desired folder structure:
    - `command: 'mkdir -p bad.multiplayer-${{ github.ref_name }}/addons; cp -r addons/bad.multiplayer bad.multiplayer-${{ github.ref_name }}/addons'`

### Setting the release artifact

Here I used `gh-release` to create a release that points to the zip created above:
- `'bad.multiplayer-${{ github.ref_name }}.zip'`