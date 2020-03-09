# Power Cloud CLI for Google Cloud Platform
## List of pcloud commands
* [ pcloud](#pcloud)
* [ pcloud auth](#pcloud-auth)
* [ pcloud auth login](#pcloud-auth-login)
* [ pcloud auth print-access-token](#pcloud-auth-print-access-token)
* [ pcloud auth print-identity-token](#pcloud-auth-print-identity-token)
* [ pcloud auth revoke](#pcloud-auth-revoke)
* [ pcloud compute](#pcloud-compute)
* [ pcloud compute clouds](#pcloud-compute-clouds)
* [ pcloud compute clouds describe](#pcloud-compute-clouds-describe)
* [ pcloud compute clouds list](#pcloud-compute-clouds-list)
* [ pcloud compute images](#pcloud-compute-images)
* [ pcloud compute images create](#pcloud-compute-images-create)
* [ pcloud compute images delete](#pcloud-compute-images-delete)
* [ pcloud compute images describe](#pcloud-compute-images-describe)
* [ pcloud compute images export](#pcloud-compute-images-export)
* [ pcloud compute images import](#pcloud-compute-images-import)
* [ pcloud compute images list](#pcloud-compute-images-list)
* [ pcloud compute instances](#pcloud-compute-instances)
* [ pcloud compute instances attach-network](#pcloud-compute-instances-attach-network)
* [ pcloud compute instances attach-volume](#pcloud-compute-instances-attach-volume)
* [ pcloud compute instances capture](#pcloud-compute-instances-capture)
* [ pcloud compute instances console](#pcloud-compute-instances-console)
* [ pcloud compute instances create](#pcloud-compute-instances-create)
* [ pcloud compute instances delete](#pcloud-compute-instances-delete)
* [ pcloud compute instances describe](#pcloud-compute-instances-describe)
* [ pcloud compute instances detach-network](#pcloud-compute-instances-detach-network)
* [ pcloud compute instances detach-volume](#pcloud-compute-instances-detach-volume)
* [ pcloud compute instances list](#pcloud-compute-instances-list)
* [ pcloud compute instances reboot](#pcloud-compute-instances-reboot)
* [ pcloud compute instances start](#pcloud-compute-instances-start)
* [ pcloud compute instances stop](#pcloud-compute-instances-stop)
* [ pcloud compute instances update](#pcloud-compute-instances-update)
* [ pcloud compute networks](#pcloud-compute-networks)
* [ pcloud compute networks create](#pcloud-compute-networks-create)
* [ pcloud compute networks delete](#pcloud-compute-networks-delete)
* [ pcloud compute networks describe](#pcloud-compute-networks-describe)
* [ pcloud compute networks list](#pcloud-compute-networks-list)
* [ pcloud compute networks update](#pcloud-compute-networks-update)
* [ pcloud compute sshkeys](#pcloud-compute-sshkeys)
* [ pcloud compute sshkeys create](#pcloud-compute-sshkeys-create)
* [ pcloud compute sshkeys delete](#pcloud-compute-sshkeys-delete)
* [ pcloud compute sshkeys describe](#pcloud-compute-sshkeys-describe)
* [ pcloud compute sshkeys list](#pcloud-compute-sshkeys-list)
* [ pcloud compute sshkeys update](#pcloud-compute-sshkeys-update)
* [ pcloud compute volumes](#pcloud-compute-volumes)
* [ pcloud compute volumes create](#pcloud-compute-volumes-create)
* [ pcloud compute volumes delete](#pcloud-compute-volumes-delete)
* [ pcloud compute volumes describe](#pcloud-compute-volumes-describe)
* [ pcloud compute volumes list](#pcloud-compute-volumes-list)
* [ pcloud compute volumes setboot](#pcloud-compute-volumes-setboot)
* [ pcloud compute volumes update](#pcloud-compute-volumes-update)
* [ pcloud config](#pcloud-config)
* [ pcloud config list](#pcloud-config-list)
* [ pcloud config set](#pcloud-config-set)
* [ pcloud config set account](#pcloud-config-set-account)
* [ pcloud config set cloud](#pcloud-config-set-cloud)
* [ pcloud docs](#pcloud-docs)
* [ pcloud version](#pcloud-version)
***
## pcloud

CLI for IBM® Power Systems™ for GCP

### Synopsis

CLI for IBM® Power Systems™ for Google Cloud Platform.

 The pcloud command line tool allows you to create and manage the lifecycle of VMs
 on your IBM Power Systems for Google Cloud instance. 

 You can use the pcloud command line tool to manage related resources such as VM 
 images and data volumes. 

 The pcloud command line tool is a stand alone executable file that is available
 for use on Mac, Windows, and Linux operating systems.

 You can use the --help option with all subcommands to get additional information
 and available options for each of the operations. 
 
 You can run the "pcloud docs" command to generate an up-to-date directory of 
 documentation topics that are markdown (.md) files.

```
pcloud [flags]
```

### Options

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -h, --help               help for pcloud
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud auth](pcloud_auth.md)	 - Authorization for pcloud
* [pcloud compute](pcloud_compute.md)	 - pcloud compute
* [pcloud config](pcloud_config.md)	 - Configuration for pcloud
* [pcloud docs](pcloud_docs.md)	 - Generate documentation for pcloud
* [pcloud version](pcloud_version.md)	 - Get current server and pcloud version

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud auth

Authorization for pcloud

### Synopsis

Commands to authorize pcloud.

 Possibility to login, print-access-token, print-identity-token, revoke.
 
 Before you can start using the pcloud tool, you must have an available Power Cloud
 instance that is provisioned and attached to a selected GCP project within your
 organization. This process occurs when you subscribe to the offering in the GCP
 Marketplace. Next, run the "pcloud auth login" command to authenticate to your 
 cloud instance. When you authenticate, you must use the registered Google 
 identity that is associated with the organization and the billing account 
 that is used in the subscription. Running the "pcloud auth login" command provides
 you with a unique code to register your pcloud instance.

```
pcloud auth [flags]
```

### Options

```
  -h, --help   help for auth
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud](pcloud.md)	 - CLI for IBM® Power Systems™ for GCP
* [pcloud auth login](pcloud_auth_login.md)	 - Login for pcloud
* [pcloud auth print-access-token](pcloud_auth_print-access-token.md)	 - Print access token
* [pcloud auth print-identity-token](pcloud_auth_print-identity-token.md)	 - Print identity token
* [pcloud auth revoke](pcloud_auth_revoke.md)	 - Revoke credentials for pcloud

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud auth login

Login for pcloud

### Synopsis

Login for pcloud.
 To prompt the user to login to pcloud with instructions.

```
pcloud auth login [flags]
```

### Options

```
  -h, --help   help for login
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud auth](pcloud_auth.md)	 - Authorization for pcloud

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud auth print-access-token

Print access token

### Synopsis

Print access token characteristics.

```
pcloud auth print-access-token [flags]
```

### Options

```
  -h, --help   help for print-access-token
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud auth](pcloud_auth.md)	 - Authorization for pcloud

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud auth print-identity-token

Print identity token

### Synopsis

Print identity token characteristics.

```
pcloud auth print-identity-token [flags]
```

### Options

```
  -h, --help   help for print-identity-token
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud auth](pcloud_auth.md)	 - Authorization for pcloud

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud auth revoke

Revoke credentials for pcloud

### Synopsis

Revoke credentials for pcloud: effectively logout.

```
pcloud auth revoke [flags]
```

### Options

```
  -h, --help   help for revoke
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud auth](pcloud_auth.md)	 - Authorization for pcloud

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute

pcloud compute

### Synopsis

pcloud compute CLI gives access to "clouds", "images", "instances", "networks", "sshkeys", "volumes" subcommands

```
pcloud compute [flags]
```

### Options

```
  -h, --help   help for compute
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud](pcloud.md)	 - CLI for IBM® Power Systems™ for GCP
* [pcloud compute clouds](pcloud_compute_clouds.md)	 - Cloud commands
* [pcloud compute images](pcloud_compute_images.md)	 - Image management commands
* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands
* [pcloud compute networks](pcloud_compute_networks.md)	 - Network management commands
* [pcloud compute sshkeys](pcloud_compute_sshkeys.md)	 - SSH Keys management commands
* [pcloud compute volumes](pcloud_compute_volumes.md)	 - Volume management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute clouds

Cloud commands

### Synopsis

Commands to manage Cloud Instance(s).
 Possibility to list, describe Cloud Instance(s).

```
pcloud compute clouds [flags]
```

### Options

```
  -h, --help   help for clouds
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute](pcloud_compute.md)	 - pcloud compute
* [pcloud compute clouds describe](pcloud_compute_clouds_describe.md)	 - Describe Cloud Instance
* [pcloud compute clouds list](pcloud_compute_clouds_list.md)	 - List Clouds

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute clouds describe

Describe Cloud Instance

### Synopsis

Describe Cloud Instance with details.
 Output format depends on --format option.

```
pcloud compute clouds describe <cloudID> [flags]
```

### Options

```
  -h, --help   help for describe
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute clouds](pcloud_compute_clouds.md)	 - Cloud commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute clouds list

List Clouds

### Synopsis

List Clouds.
 Clouds details are displayed with --long option.
 Output format depends on --format option.

```
pcloud compute clouds list [flags]
```

### Options

```
  -h, --help   help for list
  -l, --long   Print detailed info of each Cloud
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute clouds](pcloud_compute_clouds.md)	 - Cloud commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute images

Image management commands

### Synopsis

Image management commands.

 Before you can create your first VM on your Power cloud instance, you must 
 have a VM image in your cloud instance catalog. IBM provides a few stock images.
 These stock images are ideal for creating your first VM. The service also 
 supports options to bring your own images.

 To view available stock images, run the "pcloud compute images list --available" command.
 
 Possibility to create, list, describe, import, export, delete Image(s).
 

```
pcloud compute images [flags]
```

### Options

```
  -h, --help   help for images
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute](pcloud_compute.md)	 - pcloud compute
* [pcloud compute images create](pcloud_compute_images_create.md)	 - Create an Image
* [pcloud compute images delete](pcloud_compute_images_delete.md)	 - Delete Images
* [pcloud compute images describe](pcloud_compute_images_describe.md)	 - Describe Image
* [pcloud compute images export](pcloud_compute_images_export.md)	 - Export a deployable Image
* [pcloud compute images import](pcloud_compute_images_import.md)	 - Import a new Image for a Cloud Instance
* [pcloud compute images list](pcloud_compute_images_list.md)	 - List Images

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute images create

Create an Image

### Synopsis

Create an Image for a Cloud Instance from available Images.
 Note that ImageID can be used as parameter instead of ImageName.

```
pcloud compute images create <ImageName> [flags]
```

### Options

```
  -h, --help   help for create
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute images](pcloud_compute_images.md)	 - Image management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute images delete

Delete Images

### Synopsis

Delete Images from a Cloud. 
 Several Images can be deleted at the same time.
 Note that ImageID can be used as parameter instead of ImageName.

```
pcloud compute images delete <ImageName> [<ImageName> ...] [flags]
```

### Options

```
  -h, --help    help for delete
  -q, --quiet   Quiet deletion (no confirmation is required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute images](pcloud_compute_images.md)	 - Image management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute images describe

Describe Image

### Synopsis

Describe with details, 
 either one Image available for all Clouds, 
 or     one Image of a particular Cloud. 
 Note that ImageID can be used as parameter instead of ImageName. 
 Output format depends on --format option.

```
pcloud compute images describe <ImageName> [flags]
```

### Options

```
  -h, --help   help for describe
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute images](pcloud_compute_images.md)	 - Image management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute images export

Export a deployable Image

### Synopsis

Export a deployable Image.
 Note that ImageID can be used as parameter instead of ImageName.

```
pcloud compute images export <ImageName> --bucketname <Bucket> --accesskey <AccessKey> --secretkey <SecretKey> [flags]
```

### Options

```
  -a, --accesskey string    Cloud Storage Access Key (required)
  -b, --bucketname string   Cloud Storage Bucket (bucket name plus optional folders): bucket-name[/folder/../..] (required)
  -h, --help                help for export
  -s, --secretkey string    Cloud Storage Secret Key (required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute images](pcloud_compute_images.md)	 - Image management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute images import

Import a new Image for a Cloud Instance

### Synopsis

Import a new Image for a Cloud Instance.
 Note that ImageID can be used as parameter instead of ImageName.

```
pcloud compute images import <ImageName> --bucketname <Bucket> --filename <ImageFileName> --accesskey <AccessKey> --secretkey <SecretKey> [flags]
```

### Options

```
  -a, --accesskey string     Cloud Storage Access Key (required)
  -b, --bucketname string    Cloud Storage Bucket (bucket name plus optional folders): bucket-name[/folder/../] (required)
  -f, --filename string      Cloud Storage Image File Name, should end with .ova, .ova.gz, .tar, .tar.gz or .tgz (required)
  -h, --help                 help for import
  -s, --secretkey string     Cloud Storage Secret Key (required)
  -T, --storagetype string   Storage Type (must be one of {"standard", "ssd"}) (default "standard")
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute images](pcloud_compute_images.md)	 - Image management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute images list

List Images

### Synopsis

List Images in the Cloud Instance. 
 With --available, list available Images in the Power Cloud Public Repository. 
 Images details are displayed with --long option. 
 Images can be filtered out with --filter option. 
 Output format depends on --format option.

```
pcloud compute images list [flags]
```

### Options

```
  -a, --available       List available images to copy into Cloud Instance
  -f, --filter string   Set search filter. 
                         Filters can be any boolean expression built on Image attributes from this list: CreationDate ImageID LastUpdateDate Name Servers Size State StorageType Volumes Architecture ContainerFormat DiskFormat Endianness ImageType OperatingSystem
  -h, --help            help for list
  -l, --long            Print detailed info of each Image
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute images](pcloud_compute_images.md)	 - Image management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances

VM Instances management commands

### Synopsis

VM Instances management commands.
 Possibility to create, list, describe, update, delete VM Instance.
 Possibility to start, stop, reboot VM Instance(s).
 Possibility to start, stop, reboot VM Instance(s).
 Possibility to capture VM Instance.

```
pcloud compute instances [flags]
```

### Options

```
  -h, --help   help for instances
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute](pcloud_compute.md)	 - pcloud compute
* [pcloud compute instances attach-network](pcloud_compute_instances_attach-network.md)	 - Attach a Network to a VM Instance
* [pcloud compute instances attach-volume](pcloud_compute_instances_attach-volume.md)	 - Attach a Volume to a VM Instance
* [pcloud compute instances capture](pcloud_compute_instances_capture.md)	 - Capture a VM Instance and create a deployable Image
* [pcloud compute instances console](pcloud_compute_instances_console.md)	 - Get Console URL of VM Instance
* [pcloud compute instances create](pcloud_compute_instances_create.md)	 - Create a VM Instance
* [pcloud compute instances delete](pcloud_compute_instances_delete.md)	 - Delete VM Instances
* [pcloud compute instances describe](pcloud_compute_instances_describe.md)	 - Describe VM Instance
* [pcloud compute instances detach-network](pcloud_compute_instances_detach-network.md)	 - Detach a Network from a VM Instance
* [pcloud compute instances detach-volume](pcloud_compute_instances_detach-volume.md)	 - Detach a Volume from a VM Instance
* [pcloud compute instances list](pcloud_compute_instances_list.md)	 - List VM Instances
* [pcloud compute instances reboot](pcloud_compute_instances_reboot.md)	 - Reboot VM Instances
* [pcloud compute instances start](pcloud_compute_instances_start.md)	 - Start VM Instances
* [pcloud compute instances stop](pcloud_compute_instances_stop.md)	 - Stop VM Instances
* [pcloud compute instances update](pcloud_compute_instances_update.md)	 - Update a VM Instance

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances attach-network

Attach a Network to a VM Instance

### Synopsis

Attach a Network to a VM Instance in IBM Power Cloud.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances attach-network <InstanceName> --network <NetworkName[:IPAddress]> [flags]
```

### Options

```
  -h, --help             help for attach-network
  -n, --network string   Network to attach to the VM Instance (value must follow the <NetworkName[:IPAddress]> form, note that 'NetworkID' can be provided instead of 'NetworkName', 'IPAddress' is optional) (required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances attach-volume

Attach a Volume to a VM Instance

### Synopsis

Attach a Volume to a VM Instance in IBM Power Cloud.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances attach-volume <InstanceName> --volume <VolumeID> [flags]
```

### Options

```
  -h, --help            help for attach-volume
  -v, --volume string   Volume to attach to the VM Instance (note that 'VolumeName' or 'VolumeID' can be used) (required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances capture

Capture a VM Instance and create a deployable Image

### Synopsis

Capture a VM Instance and create a deployable Image.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances capture <InstanceName> --destination image-catalog --name <ImageName>
  pcloud compute instances capture <InstanceName> --destination [cloud-storage|both] --name <ImageName> --bucketname <Bucket> --accesskey <AccessKey> --secretkey <SecretKey> [flags]
```

### Options

```
  -a, --accesskey string     Cloud Storage Access Key
  -b, --bucketname string    Cloud Storage Bucket (bucket name plus optional folders): bucket-name[/folder/../..]
  -d, --destination string   Destination for the Deployable Image (must be one of {'image-catalog', 'cloud-storage', 'both'}) (required)
  -h, --help                 help for capture
  -n, --name string          Name for the created Deployable Image (required)
  -s, --secretkey string     Cloud Storage Secret Key
  -v, --volume strings       Data volumes you want to include in the capture (several --volume allowed, note that 'VolumeID' or 'VolumeName' can be used).
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances console

Get Console URL of VM Instance

### Synopsis

Get Console URL of VM Instance in IBM Power Cloud.
 
 To initially access a VM Instance, you can use the 
 "pcloud compute instances console <InstanceName>" subcommand. This subcommand 
  generates a url that can be used in your web browser to access the console 
  of the VM.
  
  Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances console <InstanceName> [flags]
```

### Options

```
  -h, --help   help for console
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances create

Create a VM Instance

### Synopsis

Create a VM Instance in IBM Power Cloud.

 Most of the flags have default values, but you must enter the VM image name and the network name.
 You can list the images of your Cloud by running the "pcloud compute images list" command.
 You can list the available networks by running the "pcloud compute networks list" command.
 
 Creating a new VM instance can take a few minutes to fully complete. You can look at the state 
 of the VM by using the "pcloud compute instances describe" subcommand.

```
pcloud compute instances create <InstanceName> --image <ImageName> --network <NetworkName[:IPAddress]> [flags]
```

### Options

```
  -a, --affinityPolicy string   Affinity policy for replicants being created (must be one of {"anti-affinity", "none"}) (default "none")
  -c, --cores float             Number of cores to allocate to the VM Instance (default 2)
  -h, --help                    help for create
  -i, --image string            Image to allocate to the VM Instance (note that 'ImageID' or 'ImageName' can be used) (required)
  -k, --keypair string          SSHKeyPair Name
  -m, --memory float            Memory size (in GB) to allocate to the VM Instance (default 4)
  -M, --migratable              Indicates if the VM Instance is allowed to migrate between hosts
  -s, --namingScheme string     Replicants naming scheme (must be one of {"prefix", "suffix"}) (default "suffix")
  -n, --network strings         Networks to assign to the VM Instance (several --network allowed, note that 'NetworkID' or 'NetworkName' can be used) (required)
  -t, --proctype string         Shared or Dedicated Processing Pool (must be one of {"shared", "dedicated"}) (default "dedicated")
  -r, --replicants float        Number of replicants (default 1)
  -T, --storagetype string      Storage type for VMInstance deployment (required only if image is a "stock" image). Must be one of {"standard", "ssd"}
  -u, --userdata string         Cloud-init user defined data file (optional, if necessary data are uuencoded before being sent)
  -v, --volume strings          Volumes to assign to the VM Instance (several --volume allowed, note that 'VolumeID' or 'VolumeName' can be used)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances delete

Delete VM Instances

### Synopsis

Delete VM Instances from a Cloud. 
 Several VM Instances can be deleted at the same time.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances delete <InstanceName> [<InstanceName> ...] [flags]
```

### Options

```
  -h, --help    help for delete
  -q, --quiet   Quiet deletion (no confirmation is required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances describe

Describe VM Instance

### Synopsis

Describe VM Instance with details.
 Output format depends on --format option.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances describe <InstanceName> [flags]
```

### Options

```
  -h, --help   help for describe
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances detach-network

Detach a Network from a VM Instance

### Synopsis

Detach a Network from a VM Instance in IBM Power Cloud.
 If "macAddress" is not specified, then a confirmation is asked to the user to verify that all attachments for that given network can be detached.
 If "macAddress" is specified, only that single attachment is detached from the given network (no confirmation is required).
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances detach-network <InstanceName> --network <NetworkName> [flags]
```

### Options

```
  -h, --help                help for detach-network
  -m, --macAddress string   MAC address to detach (optional). If no MAC address is provided, all attachments of the Network are detached after user confirmation
  -n, --network string      Network to detach from the VM Instance (note that 'NetworkName' or 'NetworkID' can be used) (required)
  -q, --quiet               Quiet detach (no confirmation is required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances detach-volume

Detach a Volume from a VM Instance

### Synopsis

Detach a Volume from a VM Instance in IBM Power Cloud.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances detach-volume <InstanceName> --volume <VolumeName> [flags]
```

### Options

```
  -h, --help            help for detach-volume
  -v, --volume string   Volume to detach from the VM Instance (note that 'VolumeName' or 'VolumeID' can be used) (required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances list

List VM Instances

### Synopsis

List VM Instances of Cloud Instance.
 VM Instances details are displayed with --long option.
 VM Instances can be filtered out with --filter option.
 Output format depends on --format option.

```
pcloud compute instances list [flags]
```

### Options

```
  -f, --filter string   Set search filter. 
                         Filters can be any boolean expression built on VM Instance attributes from this list: ImageID Memory Migratable NetworkIDs ProcType Processors PvmInstanceID ServerName SoftwareLicenses Status StorageType VolumeIDs
  -h, --help            help for list
  -l, --long            Print detailed info of each VM Instance
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances reboot

Reboot VM Instances

### Synopsis

Reboot VM Instances in the IBM Power Cloud.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances reboot <InstanceName> [<InstanceName> ...] [flags]
```

### Options

```
  -h, --help   help for reboot
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances start

Start VM Instances

### Synopsis

Start VM Instances in the IBM Power Cloud.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances start <InstanceName> [<InstanceName> ...] [flags]
```

### Options

```
  -h, --help   help for start
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances stop

Stop VM Instances

### Synopsis

Stop VM Instances in the IBM Power Cloud.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances stop <InstanceName> [<InstanceName> ...] [flags]
```

### Options

```
  -h, --help   help for stop
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute instances update

Update a VM Instance

### Synopsis

Update a VM Instance in IBM Power Cloud.
 Note that InstanceID can be used as parameter instead of InstanceName.

```
pcloud compute instances update <InstanceName> [flags]
```

### Options

```
  -c, --cores float         New number of cores to allocate to the VM instance
  -h, --help                help for update
  -m, --memory float        New memory size (in GB) to allocate to the VM instance
  -M, --migratable string   Indicates if the VM Instance is allowed to migrate between hosts [yes/no]
  -n, --name string         New name of the VM Instance
  -t, --proctype string     New Processing Type (must be one of {"shared", "dedicated"})
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute instances](pcloud_compute_instances.md)	 - VM Instances management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute networks

Network management commands

### Synopsis

Network management commands.
 Possibility to create, describe, list, update, delete Network(s).

```
pcloud compute networks [flags]
```

### Options

```
  -h, --help   help for networks
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute](pcloud_compute.md)	 - pcloud compute
* [pcloud compute networks create](pcloud_compute_networks_create.md)	 - Create a Network
* [pcloud compute networks delete](pcloud_compute_networks_delete.md)	 - Delete Networks
* [pcloud compute networks describe](pcloud_compute_networks_describe.md)	 - Describe Network
* [pcloud compute networks list](pcloud_compute_networks_list.md)	 - List Networks
* [pcloud compute networks update](pcloud_compute_networks_update.md)	 - Update a Network

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute networks create

Create a Network

### Synopsis

Create a Network for a Cloud.

```
pcloud compute networks create <NetworkName> --cidr <CIDR> --range <startIP-endIP[,startIP-endIP]> [flags]
```

### Options

```
  -c, --cidr string      Network in CIDR notation (192.168.0.0/24) (required)
  -d, --dns strings      DNS Server (several --dns allowed)
  -g, --gateway string   Gateway
  -h, --help             help for create
  -r, --range string     IP address ranges, format: startIP-endIP[,startIP-endIP] (required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute networks](pcloud_compute_networks.md)	 - Network management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute networks delete

Delete Networks

### Synopsis

Delete Networks from a Cloud. 
 Several Networks can be deleted at the same time.
 Note that NetworkID can be used as parameter instead of NetworkName.

```
pcloud compute networks delete <NetworkName> [<NetworkName> ...] [flags]
```

### Options

```
  -h, --help    help for delete
  -q, --quiet   Quiet deletion (no confirmation is required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute networks](pcloud_compute_networks.md)	 - Network management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute networks describe

Describe Network

### Synopsis

Describe Network with details.
 Output format depends on --format option.
 Note that NetworkID can be used as parameter instead of NetworkName.

```
pcloud compute networks describe <NetworkName> [flags]
```

### Options

```
  -h, --help   help for describe
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute networks](pcloud_compute_networks.md)	 - Network management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute networks list

List Networks

### Synopsis

List Networks of Cloud Instance.
 Networks details are displayed with --long option.
 Networks can be filtered out with --filter option.
 Output format depends on --format option.

```
pcloud compute networks list [flags]
```

### Options

```
  -f, --filter string   Set search filter. 
                         Filters can be any boolean expression built on Network attributes from this list: Cidr DNSServers Gateway IPAddressMetrics IPAddressRanges Name NetworkID PublicIPAddressRanges Type VlanID
  -h, --help            help for list
  -l, --long            Print detailed info of each Network
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute networks](pcloud_compute_networks.md)	 - Network management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute networks update

Update a Network

### Synopsis

Update a Network for a Cloud.
 Note that NetworkID can be used as parameter instead of NetworkName.

```
pcloud compute networks update <NetworkName> [flags]
```

### Options

```
  -d, --dns strings      DNS Server (several --dns allowed)
  -g, --gateway string   Gateway
  -h, --help             help for update
  -n, --name string      New name of network
  -r, --range string     IP address ranges, format: startIP-endIP[,startIP-endIP]
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute networks](pcloud_compute_networks.md)	 - Network management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute sshkeys

SSH Keys management commands

### Synopsis

SSH Keys management commands.
 Possibility to create, list, describe, update, delete SSH Key(s).
 One SSH Key can be associated to a VM Instance at VM instance creation time.

### Options

```
  -h, --help   help for sshkeys
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute](pcloud_compute.md)	 - pcloud compute
* [pcloud compute sshkeys create](pcloud_compute_sshkeys_create.md)	 - Create a SSH Key
* [pcloud compute sshkeys delete](pcloud_compute_sshkeys_delete.md)	 - Delete SSH Keys
* [pcloud compute sshkeys describe](pcloud_compute_sshkeys_describe.md)	 - Describe SSH Key
* [pcloud compute sshkeys list](pcloud_compute_sshkeys_list.md)	 - List SSH Keys
* [pcloud compute sshkeys update](pcloud_compute_sshkeys_update.md)	 - Update a SSH Key

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute sshkeys create

Create a SSH Key

### Synopsis

Create a SSH Key.
 SSH Key can be created without SSH public key, which can be added later on.

```
pcloud compute sshkeys create <SSHKeyName> [flags]
```

### Options

```
  -h, --help               help for create
  -p, --publickey string   SSH public key
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute sshkeys](pcloud_compute_sshkeys.md)	 - SSH Keys management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute sshkeys delete

Delete SSH Keys

### Synopsis

Delete SSH Keys.
 Several SSH Keys can be deleted at the same time.

```
pcloud compute sshkeys delete <SSHKeyName> [<SSHKeyName> ...] [flags]
```

### Options

```
  -h, --help    help for delete
  -q, --quiet   Quiet deletion (no confirmation is required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute sshkeys](pcloud_compute_sshkeys.md)	 - SSH Keys management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute sshkeys describe

Describe SSH Key

### Synopsis

Describe SSH Key with details.
 Output format depends on --format option.

```
pcloud compute sshkeys describe <SSHKeyName> [flags]
```

### Options

```
  -h, --help   help for describe
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute sshkeys](pcloud_compute_sshkeys.md)	 - SSH Keys management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute sshkeys list

List SSH Keys

### Synopsis

List SSH Keys with details.
 Output format depends on --format option.

```
pcloud compute sshkeys list [flags]
```

### Options

```
  -h, --help   help for list
  -l, --long   Print detailed info of each SSHKey
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute sshkeys](pcloud_compute_sshkeys.md)	 - SSH Keys management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute sshkeys update

Update a SSH Key

### Synopsis

Update a SSH Key's name or public key.

```
pcloud compute sshkeys update <SSHKeyName> [flags]
```

### Options

```
  -h, --help               help for update
  -k, --keyname string     new SSH Key Name
  -p, --publickey string   New SSH public key
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute sshkeys](pcloud_compute_sshkeys.md)	 - SSH Keys management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute volumes

Volume management commands

### Synopsis

Volume management commands.

 You can create more data volumes to hold application data or support multi-disk 
 use cases with your VMs by using the "pcloud compute volumes" subcommand. 
 
 Possibility to create, describe, list, update, delete Volume(s).
 Possibility to attach, detach, list, describe Volume(s) to/from a VM instance.


```
pcloud compute volumes [flags]
```

### Options

```
  -h, --help   help for volumes
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute](pcloud_compute.md)	 - pcloud compute
* [pcloud compute volumes create](pcloud_compute_volumes_create.md)	 - Create a Volume
* [pcloud compute volumes delete](pcloud_compute_volumes_delete.md)	 - Delete Volumes
* [pcloud compute volumes describe](pcloud_compute_volumes_describe.md)	 - Describe Volume
* [pcloud compute volumes list](pcloud_compute_volumes_list.md)	 - List Volumes
* [pcloud compute volumes setboot](pcloud_compute_volumes_setboot.md)	 - Set as boot Volume
* [pcloud compute volumes update](pcloud_compute_volumes_update.md)	 - Update a Volume

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute volumes create

Create a Volume

### Synopsis

Create a Volume for a Cloud.

```
pcloud compute volumes create <VolumeName> --type <Type> [flags]
```

### Options

```
  -a, --affinityPolicy string   Affinity policy for data volume being created (must be one of {"affinity", "anti-affinity"}, , requires --affinityVolume to be specified)
                                 - "affinity": uses the same storage provider that the specified affinityVolume was created in. 
                                 - "anti-affinity": uses any storage provider that is not the same as the storage provider the affinityVolume is in.
  -v, --affinityVolume string   Volume (ID or Name) to base volume affinity policy against (required if --affinityPolicy is provided)
  -h, --help                    help for create
  -S, --shareable               Indicates if the volume is shareable between VMs
  -s, --size float              Volume Size (GB) (default 10)
  -T, --type string             Type of Disk (must be one of {"standard", "ssd"}) (required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute volumes](pcloud_compute_volumes.md)	 - Volume management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute volumes delete

Delete Volumes

### Synopsis

Delete Volume(s) from a Cloud. 
 Several volumes can be deleted at the same time.
 Note that VolumeID can be used as parameter instead of VolumeName

```
pcloud compute volumes delete <VolumeName> [<VolumeName> ] [flags]
```

### Options

```
  -h, --help    help for delete
  -q, --quiet   Quiet deletion (no confirmation is required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute volumes](pcloud_compute_volumes.md)	 - Volume management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute volumes describe

Describe Volume

### Synopsis

Describe Volume with details.
 Output format depends on --format option.,
 Note that VolumeID can be used as parameter instead of VolumeName.

```
pcloud compute volumes describe <VolumeName> [flags]
```

### Options

```
  -h, --help   help for describe
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute volumes](pcloud_compute_volumes.md)	 - Volume management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute volumes list

List Volumes

### Synopsis

List Volume(s) of Cloud Instance (if no --instance parameter is provided).
 List Volume(s) attached to a VM Instance (if --instance parameter is provided).
 Volumes details are displayed with --long option.
 Volumes can be filtered out with --filter option.
 Output format depends on --format option.

```
pcloud compute volumes list [flags]
```

### Options

```
  -a, --affinity          List volumes in affinity with a VM Instance (note that --instance must be set)
  -f, --filter string     Set search filter. 
                           Filters can be any boolean expression built on Volume attributes from this list: BootVolume Bootable CreationDate DeleteOnTermination DiskType LastUpdateDate Name PvmInstanceIDs Shareable Size State VolumeID
  -h, --help              help for list
  -i, --instance string   Without -a option, VM Instance to see its attached volumes.
                           With -a option, VM Instance to see its affinity volumes.
                           (note that 'InstanceID' or 'InstanceName' can be used)
  -l, --long              Print detailed info of each Volume
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute volumes](pcloud_compute_volumes.md)	 - Volume management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute volumes setboot

Set as boot Volume

### Synopsis

Set a Volume as a boot Volume of a VMInstance.
 Note that VolumeID can be used as parameter instead of VolumeName.

```
pcloud compute volumes setboot <VolumeName> [flags]
```

### Options

```
  -h, --help              help for setboot
  -i, --instance string   VM Instance Name
  -q, --quiet             Quiet setboot (no confirmation is required)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute volumes](pcloud_compute_volumes.md)	 - Volume management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud compute volumes update

Update a Volume

### Synopsis

Update a Volume for a Cloud Instance.
 Note that VolumeID can be used as parameter instead of VolumeName.

```
pcloud compute volumes update <VolumeName> [flags]
```

### Options

```
  -B, --bootable string    Indicates if the volume is boot capable [yes/no]
  -h, --help               help for update
  -n, --name string        New Volume name
  -S, --shareable string   Indicates if the volume is shareable between VMs [yes/no]
  -s, --size float         New Volume size (GB)
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud compute volumes](pcloud_compute_volumes.md)	 - Volume management commands

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud config

Configuration for pcloud

### Synopsis

Commands configuration to manage pcloud config.
 Possibility to set, list properties.
 

```
pcloud config [flags]
```

### Options

```
  -h, --help   help for config
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud](pcloud.md)	 - CLI for IBM® Power Systems™ for GCP
* [pcloud config list](pcloud_config_list.md)	 - List Cloud properties
* [pcloud config set](pcloud_config_set.md)	 - Set pcloud configurations

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud config list

List Cloud properties

### Synopsis

List Cloud properties

```
pcloud config list [flags]
```

### Options

```
  -h, --help   help for list
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud config](pcloud_config.md)	 - Configuration for pcloud

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud config set

Set pcloud configurations

### Synopsis

Set Configuration Parameters

### Options

```
  -h, --help   help for set
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud config](pcloud_config.md)	 - Configuration for pcloud
* [pcloud config set account](pcloud_config_set_account.md)	 - Set Account
* [pcloud config set cloud](pcloud_config_set_cloud.md)	 - Set Cloud

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud config set account

Set Account

### Synopsis

Set Account property

```
pcloud config set account <AccountID> [flags]
```

### Options

```
  -h, --help   help for account
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud config set](pcloud_config_set.md)	 - Set pcloud configurations

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud config set cloud

Set Cloud

### Synopsis

Set Cloud property

```
pcloud config set cloud <CloudID> [flags]
```

### Options

```
  -h, --help   help for cloud
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud config set](pcloud_config_set.md)	 - Set pcloud configurations

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud docs

Generate documentation for pcloud

### Synopsis

Generate documentation for pcloud command (Markdown format),
 from the current directory into "pcloud-doc" default directory.
 Output documentation directory can be set with --dir option

```
pcloud docs [flags]
```

### Options

```
  -d, --dir string   Directory for pcloud documentation
  -h, --help         help for docs
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud](pcloud.md)	 - CLI for IBM® Power Systems™ for GCP

###### Auto generated by spf13/cobra on 2-Mar-2020
***
## pcloud version

Get current server and pcloud version

### Synopsis

Get current server and pcloud version.

```
pcloud version [flags]
```

### Options

```
  -h, --help   help for version
```

### Options inherited from parent commands

```
  -F, --format string      Available formats: 'table', 'yaml', 'json', 'csv'.
                            Default is command specific.
                            Can be used with describe and list subcommands.
  -D, --log.dir string     Override Log file directory
  -L, --log.file string    Override Log file name
  -V, --verbosity string   Override Log verbosity
```

### SEE ALSO

* [pcloud](pcloud.md)	 - CLI for IBM® Power Systems™ for GCP

###### Auto generated by spf13/cobra on 2-Mar-2020
