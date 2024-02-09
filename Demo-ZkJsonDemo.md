**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Demo ZkJsonDemo

Utility for reading, writing and deleting ZooKeeper data. For simplicity, it is implemented without authentication and authorization.

The sources are [here](../tree/master/ZkJsonDemo).

Compiled applications for Windows (net8.0, net6.0) can be downloaded [here](../releases/download/v1.3.4/ZkJsonDemo.zip).

This is a console application, you can go to the directory with the ZkJsonDemo.exe file and run it without parameters.

![run0](https://github.com/Leksiqq/ZkJson.net/assets/103742789/668ce654-b45c-4849-8148-e7a9d82ae5c2)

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

![run1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/c9ff84c1-0ead-43ff-b3ff-a31f0fca75e1)

We received an exception because we did not meet the requirement that at least the parent node of the one being accessed must already be present ([ZkJsonSerializer](ZkJsonSerializer-en), description of the `Root` property)!

So let's create it manually:

![vm1](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d855bb41-196a-4abc-b9ce-a3157190ec49)

Let's run the recording from the `test.json` file in `ZooKeeper` again:

![run2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d7e0fdc2-87df-449c-854e-5b1857f7d1e3)

Successfully!

Let's look at `ZooKeeper`:


![vm2](https://github.com/Leksiqq/ZkJson.net/assets/103742789/fc0063ea-d602-4305-a383-89bc9af0d7a5)

We see that some structure similar to our data has appeared.

Now let's read the data from `ZooKeeper` to the console:

![run3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/aaa04e83-32a6-4977-a580-653f3a282320)

We received exactly the same file as the original one.

As stated in [Overview](Overview), you can read subtrees:

![run3a](https://github.com/Leksiqq/ZkJson.net/assets/103742789/0de85e50-77ff-4f03-9c1e-fa901b4c6635)

, but you cannot read nodes that do not belong to previously loaded Json objects:

![run3b](https://github.com/Leksiqq/ZkJson.net/assets/103742789/61cfc924-0886-44b1-9754-05932b3ce4c6)

Now let's read the tree taking into account inheritance. In our case, we designated the reference to the parent object with the `"base"` property. For comparison, here are screenshots with and without inheritance:

![run3c](https://github.com/Leksiqq/ZkJson.net/assets/103742789/81d0993a-11bd-428c-a961-d98350cec7b2)

- 1 and 2 are references to the same base object.
- 3 - take the properties of the base object, but rewrite the value of the `value` property and delete the `key` property.
- 4 - simply copy the properties of the base object.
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

![run5](https://github.com/Leksiqq/ZkJson.net/assets/103742789/52c457f3-7f6f-424a-9126-752e2e530865)

Let's see what happened:

![run6](https://github.com/Leksiqq/ZkJson.net/assets/103742789/d8633ad9-633b-4262-baab-7911868235ee)

As expected, the value of `./para1/name` was changed and `./para2` was removed.

Now let's try to delete the results of our experiments:

![run4](https://github.com/Leksiqq/ZkJson.net/assets/103742789/5623c2e0-29b2-48e9-b65a-7b62515798f7)
![vm3](https://github.com/Leksiqq/ZkJson.net/assets/103742789/27efb5f9-c39b-4678-a121-61fd1c7db9aa)

Nothing left.

**Previously:** ([ZkJsonException](ZkJsonException-en)) **Start:** ([Overview](Overview)) **Next:** ([Demo:TestProject1](Demo-TestProject1))