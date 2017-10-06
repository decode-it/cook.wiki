# Uses cases for cook

## Requirements coming from IDE uses cases

### A project name

If the static tree output (see [here](/gfannes/cook/issues/1)) contains all books, together with their uri and display_name, the user can set the display_name of the global namespace. This allows for an easy way to set a project name.

### All script files

If the static tree output (see [here](/gfannes/cook/issues/1)) contains all the opened script files, then 
 * the IDE can show those files
 * watch them and rebuild on changes

### Out-of-source builds

If the deploy- and/or build-directory is set, than cook should to do a complete out of source build. 

 * _<build_dir>_
   * `build.ninja`
   * `.cook`: contains all build files
  * _<deploy_dir>_: contains all target (executables, libraries )

Proposed resolvng rules:
 * `actual_build_dir = build_dir || deploy_dir || "."`
 * `actual_deploy_dir = deploy_dir || build_dir || "."`

### Cooking from whatever location

The build.ninja file does not take into account the absolute path of the source-dir. This forces the user to be in the source-dir when trying to build, i.e.,
`ninja -f <build_dir>/build.ninja`





