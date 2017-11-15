<!-- 
vim: ft=markdown 
@page Configuration 
-->
## NAME
eclipsefs - Distributed MapReduce experimental middle-ware

## SYNOPSIS
The framework is mainly governed by *ecfs*:

    ecfs [-v|--help] launch|close|status

*ecfs* will intelligently call the inner binaries:

     client master cacheserver and eclipse

## REQUIREMENTS
        
Due to the nature of the simulator, eclipsefs is expected to be executed in a cluster
 with a NFS common partition among all the nodes

 + A shared partition in all the nodes (usually home partition).
 + Individual partiton in each node (usually called scratch by convention).
 + A ruby interpreter (version >= 2.0.0) with the next gems:
   - awesome_print
   - pry
   - ffi
 + [OPTIONAL] UnitTest++ installed for running the tests

## FILES

       ~/.eclipse.json or /etc/eclipse.json for multi-user install
       {
        "name"    : "Raven cluster eclipseMR file",
        "max_job" : 1024,
       
        "log" : {
          "type" : "LOG_LOCAL6",
          "name" : "ECLIPSE"
        },
       
        "path" : {
          "filesystem" : "/home/vicente/eclipse_storage/",
          "scratch"    : "/scratch/vicente/storage",
          "ipc"        : "/scratch/vicente/socket"
        },
       
        "cache" : {
          "numbin" : 100
        },
       
        "network" : {
          "port_mapreduce" : 8008,   
          "port_cache"     : 8009,
          "iface"          : "em1",
          "master"         : "10.20.13.123",
          "nodes"          : [
            "10.20.13.124",
            "10.20.13.125",
            "10.20.13.126",
            "10.20.13.127",
            "10.20.13.128",
            "10.20.13.129",
            "10.20.13.130",
            "10.20.13.131"
          ]
        }
       }

