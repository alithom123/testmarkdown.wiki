<details>
<summary>DEV</summary>

SOURCES:
* CNN.COM
* YAHOO.COM
* TEST.COM
</details>  

<details>

<summary>FIN</summary>

__WRITERS__
* We recommend stackedit.io or dillinger.io to read/edit the markdown easily.
* IMPORTANT: PARAPHRASE ALL CITATIONS!
* Don't touch the code
* Add Meta-title - Should be the H1/Title of article ( Should include keyword )
* Add Meta-description - 12 - 24 words including the title of the article. ( Should include keyword )
* Rewrite article in your own words
* Add introduction if it is empty.
  * If introduction is already there, rewrite it.
  * Use keyword in introduction.
* Add conclusion if it is empty.
  * If conclusion is already there, rewrite it.
* Submit writing back in markdown format
* [See the template mock up](https://gyazo.com/b1c70fc6bd06c31c061b92392b4353f7) (sometimes it's easier to see where the content is going)
* [See the MarkDown Guide](https://gyazo.com/c2c4a27ab897103619cf0e9e1c02eae3) (you shouldn't need to learn more markdown than this, if so let us know and we will add it to the document)
* Use this samples as a guide for the tone of the article:
  * https://www.objectrocket.com/blog/mongodb/code-injection-in-mongodb/
* Introduction and Conclusion are the most important parts. Concentrate your efforts there.
* Try to make steps flow together if possible.
* Try to use fuller sentences for each step. For example, we might say "Here's the code to do that:"... but you should try and make it longer and less choppy.
* You can find a full finished example here: https://docs.google.com/document/d/10O_q2Z3XqvqevEQUgnNS_uF9c7p1WF07ornaMrYIBT0/edit?usp=sharing

</details>  

<details>
<summary>TB</summary>

/**
Title: 
Meta Description: 
Meta Keywords: 
Author: orkb
Template: Unstructured Tutorial
Categories: Elasticsearch
Tags: Elasticsearch
**/

## Introduction
An Elasticsearch node can run indefinitely, but you'll eventually need to shut it down for maintenance or some other reason. A graceful shut down of Elasticsearch releases system resources, making them available for other programs. For example, an Elasticsearch node that's shut down gracefully will remove itself from its cluster, synchronize translogs to disk and perform other related cleanup activities. These activities include the deletion of temporary files, which free up space on your hard drive. Another useful feature for optimizing Elasticsearch is the Curator tool, although that's beyond the scope of this article. 

* The `grep` command won't always list an active session of Elastic service, depending on the version of Unix you're using. The most reliable way to determine if Elastic is running is to navigate to the port that's running Elasticsearch in your browser. The following command shows how to navigate to port 9200, which is Elastic's default port: 

```js
http://localhost:9200/ 
``` 

## Shut Down the Node 
* If your node is running attached in your terminal, you can stop the service by pressing CTRL + C. 

* You can also decommission a node by "excluding" it from allocation and shutting it down with a cURL request. 

* The following command excludes a node from allocation: 

```bash 
curl -XPUT localhost:9200/_cluster/settings -d '{ 
"transient" :{ 
"cluster.routing.allocation.exclude._ip" : "10.0.0.1" 
} 
}';echo 
``` 

* This command shuts down Elasticsearch with a cURL request: 

```bash 
curl -XPOST 'http://localhost:9200/_shutdown' 
``` 

* The above procedure allocates the shards on the Elasticsearch to the other nodes on that cluster. Once the shards have been re-allocated, you can then shut down the node. The cURL request prevents the system from making replicas of the node. 

## Stop the Elasticsearch Service 
* If you’re running Elasticsearch as a service, you can stop it via the service management functionality included in the Elasticsearch installation. This is the simplest method for shutting down Elasticsearch on both Linux and macOS machines, since it uses a single built-in command as follows: 
```bash 
service elasticsearch stop 
``` 

* Restart the Elasticsearch service with the following command: 

```bash 
service elasticsearch restart 
``` 
## Kill the Elasticsearch Service 

* Killing the Elasticsearch service with the Unix `kill` command requires you to know Elasticsearch's process identifier (PID). You can get this information by using the following `grep` command on your terminal to list all of the Java processes currently running on your machine or server: 

```bash 
ps aux | grep java 
``` 

* The above command will return the `PID` and service name of any Java services that are currently running as follows: 

```bash 
12345 Jps 
``` 
* The `grep` command won't return anything if no Java services are running. 

* You can make your search for Elasticsearch's more precise by using the `jps` tool to find any instances of JVM that are associated with Elasticsearch as follows: 

```bash 
jps | grep Elasticsearch 
``` 

If any such instances of JVM are running, the `grep` command should output the `PID` along with the service name to your terminal as follows: 

```bash 
12345 Jps 
``` 

* Combining the commands (`jps` and `grep`) allows you to specify a search for the Elasticsearch processes as follows: 

```bash 
$ jps | grep Elasticsearch 
``` 
* The output of the above command should be the PID and process name as follows, just as it was with the Java example: 

```bash 
12345 Elasticsearch 
``` 
* Once you have the PID number for Elasticsearch, you can use the `kill` command to end the process as follows: 

```bash 
$ kill 14542 
``` 
* If the Elasticsearch service is running as a background daemon, you can also kill it with SIGTERM's `kill` command and the `-15` option followed by the PID number. The following command shows how to do this: 

```bash 
$ kill -15 {PID} 
``` 
* Another option is to use the `taskkill.exe` command as follows: 

```bash 
taskkill /pid {PID} 
``` 

## Conclusion
There are multiple ways of performing a clean shutdown of Elasticsearch to ensure it releases any resources that it's using. These step-by-step instructions explained three general methods of accomplishing this task, including shutting the Elasticsearch node down, stopping the service and killing the Elasticsearch process. They also demonstrated multiple variations of these approaches.
</details>  