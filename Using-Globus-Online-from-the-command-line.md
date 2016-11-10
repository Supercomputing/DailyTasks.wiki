Before you install the endpoint software, please register a Globus ID at https://www.globusid.org/create, which will be used for later login. 

To setup, follow the [tutorial for setting up linux environment for globus](https://docs.globus.org/how-to/globus-connect-personal-linux/#globus-connect-personal-cli)

To make scratch directories accessible to GlobusOnline, add the following lines to the file `~/.globusonline/lta/config-paths`
```
/Scr/bob,0,1\\
/Scr/scr-test-bob,0,1\\
```
where `1` means read/write permitted

Note: replace bob by the actual user name.

Reference: 

* https://docs.globus.org/faq/globus-connect-endpoints/#how_do_i_configure_accessible_directories_on_globus_connect_personal_for_linux

* https://docs.globus.org/faq/globus-connect-endpoints/#why_do_i_get_permission_denied_or_path_not_allowed_errors_on_my_endpoint

If you are copying files to Comet, use this path: 
* correct: /oasis/scratch-comet/$USER/temp_project/
* wrong:  /oasis/scratch/comet/$USER/temp_project/



## How to transfer from the command line?

1. `globusconnect -start -restrict-paths / &`
2. `ssh bob@cli.globusonline.org transfer --label "hello" xsede#stampede/home1/0123/bob/folder/ bob#workstation/home/bob/ -r`
3. `ssh bob@cli.globusonline.org status` for checking transfer status
3. `globusconnect -stop`

#### Reference
1. manual for `transfer` https://docs.globus.org/cli/reference/transfer/



#### End points for supercomputers
* psc#bridges-xsede
* xsede#BlueWaters
* xsede#stampede
* xsede#comet