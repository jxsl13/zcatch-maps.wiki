Script to create **maps.cfg**

```shell
echo 'add_vote "========== Maps ==========" "say Maps"' > maps.cfg && \
ls *.map | cut -f1 -d'.' | sort | awk '{ print "add_vote \""$0"\" \"change_map "$0"\"" }' >> maps.cfg
```

Sort existing **maps.cfg**

```shell
sort -o maps.cfg maps.cfg
```