All files in LosF reside inside a node type's directory. For example 
```
/admin/losf/config/const_files/clustername/nodetypename/filename
```

To add a file for the node type "master", create the file here.
```
# vim /admin/losf/config/const_files/clustername/master/hosts
```

The location of the file in the node type directory is unrelated to where it will be put into the node. That information is set here /admin/losf/config/config.discovery

```
[ConfigFiles]

/etc/hosts      = yes
```

Next, run the update utility and the file will be applied