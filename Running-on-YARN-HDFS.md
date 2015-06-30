# Troubleshooting

## Running out of memory when using YARN

If you are running out of memory when launching Petuum apps via YARN, you may need to edit `$HADOOP_CONF_DIR/yarn-site.xml` in order to increase the maximum amount of virtual memory that can be allocated to containers. Search for the lines

```
<property> 
<name>yarn.nodemanager.vmem-pmem-ratio</name>  
<value>100</value>
</property>
```

and increase `value` to a ratio higher than 100.