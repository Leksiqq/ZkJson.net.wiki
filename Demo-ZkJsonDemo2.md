**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Demo ZkJsonDemo

Utility for reading, writing and deleting ZooKeeper data. For simplicity, it is implemented without authentication and authorization.

The sources are [here](../tree/v2.0.3/ZkJsonDemo).

Compiled applications for Windows (net8.0, net6.0) can be downloaded [here](../releases/download/v2.0.3/ZkJsonDemo.zip).

This is a console application, you can go to the directory with the ZkJsonDemo.exe file and run it without parameters.

![run0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d7d7dd88-49b3-4435-93c1-6e3960ef6ddb)


Let's take the config.json file:
````
{
   "kafka": {
     "config1": {
       "bootstrap.servers": "vm-kafka:9092",
       "message.max.bytes": "10000000"
     }
   },
   "imapreaders": {
     "config1": {
       "host": "mail.office.lan",
       "port": 143,
       "varpath": "/leksi/microservices_demo/var/imapreaders",
       "storage": {
         "$:base": "../../storage/config1"
       }
     },
     "finance@translog.org": {
       "$:base": "config1",
       "login": "finance1",
       "password": "",
       "storage": {
         "$:base": "../../storage/config1"
       },
       "logging": {
         "$:base": "../../Logging"
       },
       "kafka": {
         "$:base": "../../kafka/config1",
         "topics": [
           "finance-e-mails",
           "all-incoming"
         ],
         "sender": "$:eval($:path(-4, 1):$:path(-3, 1))"
       },
       "test": "$:value(../../Logging/LogLevel/Default)",
       "test1": "$:value(kafka/bootstrap.servers)",
       "test2": "$:path(-2, 1)",
       "test3": "$:eval($:path(-3, 1):$:path(-2, 1) $:value(../../Logging/LogLevel/Default))",
       "test4": "$:value(port)"
     }
   },
   "storage": {
     "config1": {
       "endpoint": "vm-kafka:9000",
       "accessKey": "microservices_demo",
       "secretKey": "microservices#_demo",
       "bucket": "bucket1",
       "folder": "/leksi/microservices_demo/storage/incoming"
     }
   },
   "Logging": {
     "LogLevel": {
       "Default": "Information",
       "Microsoft.Hosting.Lifetime": "Information",
       "Debug": "Debug"
     },
     "Console": {
       "None": "None"
     },
     "Kafka": {
       "logger": {
         "$:base": "../../kafka/config1"
       }
     }
   }
}
````
and upload it to `ZooKeeper` in the `/leksi/microservices_demo/config` directory. First, let's check that it's not there:

![vm0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/189bb3d3-110f-451e-a4d7-489a286d1bf1)

Let's run the application to write from the `config.json` file in `ZooKeeper`:

![run1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/c6f47da6-850b-433d-baff-d2af0e548ddd)

We received an exception because we did not meet the requirement that at least the parent node of the one being accessed must already be present ([ZkJsonSerializer](ZkJsonSerializer-en2), description of the `Root` property)!

So let's create it manually:
![vm1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d55d49c5-9b54-4ebd-8fad-2c05439a6883)


Let's run the entry from the `config.json` file into `ZooKeeper` again:

![run2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/b3e429ac-03bb-4a98-b7de-f37a2c3842d1)

Successfully!

Let's look at `ZooKeeper`:


![vm2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/8a9610d3-9a3b-41f8-8a18-040697e06d6c)

We see that some structure similar to our data has appeared.

Now let's read the data from `ZooKeeper` to the console:

![run3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/938204a7-a8e8-4e90-ac1d-bdfad98db63d)

We received exactly the same file as the original one.

As stated in [Overview](Overview2), you can read subtrees:

![run3a](https://github.com/Leksiqq/ZkJson.net/assets/103742789/0bf81b8d-ca77-47e4-a55b-c61ef38208f6)

, but you cannot read nodes that do not belong to previously loaded Json objects:

![run3b](https://github.com/Leksiqq/ZkJson.net/assets/103742789/e0ce1535-ba0d-4033-903b-7e669137a2bb)

Now let's read the tree taking into account the commands. In our case, we designated the command prefix `"$"`. For comparison, here are screenshots next to each other without taking into account commands and taking into account:

![run3c](https://github.com/Leksiqq/ZkJson.net/assets/103742789/b2264f92-d966-4cff-99de-6a2b26e73f33)

Let's take the passwords.json file:
````
{
   "imapreaders": {
     "finance@translog.org": {
       "password": "veryS1ecr&etCombination"
     }
   }
}
````
and upload it as a **change** to `ZooKeeper` in the `/leksi/microservices_demo/config` directory.

![run5](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d516f8e2-89d3-4e87-8df5-d16b0ea51030)

Let's see what happened:

![run6](https://github.com/Leksiqq/ZkJson.net/assets/103742789/fd95f6f2-b153-4bfe-99d8-d3b6ef277145)

As expected, the value of `password` has changed.

Now let's try to delete the results of our experiments:

![run4](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d092dd4c-0c18-4649-a540-a55e73b79fa8)
![vm3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/ceee632c-0c1f-4ceb-9891-e88e02574a7d)

Nothing left.

**Previously:** ([ZkJsonException](ZkJsonException-en2)) **Start:** ([Overview](Overview2)) **Next:** ([Demo:TestProject1](Demo-TestProject12))