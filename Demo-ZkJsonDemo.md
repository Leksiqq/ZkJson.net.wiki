**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Demo ZkJsonDemo

Utility for reading, writing and deleting ZooKeeper data. For simplicity, it is implemented without authentication and authorization.

The sources are [here](../tree/master/ZkJsonDemo).

Compiled applications for Windows (net8.0, net6.0) can be downloaded [here](../releases/download/v1.3.0/ZkJsonDemo.zip).

This is a console application, you can go to the directory with the ZkJsonDemo.exe file and run it without parameters.

![run0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d2e84160-ff33-4ecb-8660-be39e862932a)

Let's take the test.json file:
````
{
   "para1": {
     "name": "zkeditor1",
     "args": [
       1,
       2,
       3,
       4
     ]
   },
   "para2": {
     "name": "zkeditor2",
     "args": [
       1,
       2,
       3,
       4
     ],
     "done": false
   }
}
````
and upload it to `ZooKeeper` in the `/ZkJsonDemo/test1` directory. First, let's check that it's not there:

![vm0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/a1032c65-ef5d-45db-a00a-4c614fb8f458)

Let's run the application to write from the `test.json` file in `ZooKeeper`:

![run1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/799d4cda-3e7a-4d7c-a25c-45301d6b4bb3)

We received an exception because we did not meet the requirement that at least the parent node of the one being accessed must already be present ([ZkJson](ZkJson-en), description of the `Root` property)!

So let's create it manually:

![vm1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d855bb41-196a-4abc-b9ce-a3157190ec49)

Let's run the recording from the `test.json` file in `ZooKeeper` again:

![run2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/dbc464fb-7552-4a7f-888d-e4ec1932ebb6)

Successfully!

Let's look at `ZooKeeper`:


![vm2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/c783c4f4-37c9-43cb-a5f6-7f4f056ee46d)

We see that some structure similar to our data has appeared.

Now let's read the data from `ZooKeeper` to the console:

![run3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/5713e6ae-89ac-44fa-87fb-b7c3ea7a0e39)

We received exactly the same file as the original one.

As stated in [Overview](Overview), you can read subtrees:

![run3a](https://github.com/Leksiqq/ZkJson.net/assets/103742789/8bc6998e-256d-4713-b6c9-348c5e54ef8b)

, but you cannot read nodes that do not belong to previously loaded Json objects:

![run3b](https://github.com/Leksiqq/ZkJson.net/assets/103742789/942c8fd2-bdda-40c1-8fce-90129794b42e)

Let's take the update.json file:
````
{
   "para1": {
     "name": "zkeditor1-new"
   },
   "para2": null
}
````
and upload it as a **change** to `ZooKeeper` in the `/ZkJsonDemo/test1` directory.

![run5](https://github.com/Leksiqq/ZkJson.net/assets/103742789/58bce793-3b6d-4377-bf40-81a0d42165bc)

Let's see what happened:

![run6](https://github.com/Leksiqq/ZkJson.net/assets/103742789/69423a9e-92ab-46d8-a222-acc4d8e89ef3)

As expected, the value of `./para1/name` was changed and `./para2` was removed.

Now let's try to delete the results of our experiments:

![run4](https://github.com/Leksiqq/ZkJson.net/assets/103742789/9def4fb4-30af-4c53-af9b-640252de44e1)
![vm3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/912d8192-197b-4073-856d-6e9e736de1bb)

Nothing left.

**Previously:** ([ZkJsonException](ZkJsonException-en)) **Start:** ([Overview](Overview)) **Next:** ([Demo:TestProject1](Demo-TestProject1))