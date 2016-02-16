# Import Snippets

- From shell history
- based on installed homebrew kegs
- other TIL's that I find useful
- saved reference docs

# Export script
Create script to export the snippets, and create a site out of them.

# Snippets to Write Up:

### UpDwn Hack
(http://updwn.co/)

```
var myTitle = 'Jen Page (all rooms named Jen Page)';
var id = '-KAKt5llsPClHGzbQAtG';
function changeIt() {
  if ($('.edit[data-id=' + id).data('title') !== myTitle) {
    optionsRef.child(id + '/title').set('myTitle');
  }
  window.setTimeout(changeIt, 1);
}
```

Source: Jen Page


### Extract and pretty print stack trace from logback logs

```
cat tmp | jq ".stack_trace" | xargs printf
```


### Formatting and Mounting an EBS volume

```
# View available disk devices and their mount points
~$ lsblk
# Check if the device already has a file system
~$ sudo file -s /dev/xvdb
# If there is no file system, create one like so
~$ sudo mkfs -t ext4 /dev/xvdb
# Create a mount point, and mount the volume
~$ sudo mkdir /data
~$ sudo mount /dev/xvdb /data
# Check that the volume was mounted properly
~$ df -h
```

Don't forget to change permissions/ ownership of the mount point depending on who/ what needs to write to it.


### Checking network utilization

```
sudo iftop -B
```


### JQ snippets

```
jq ".test"
```


