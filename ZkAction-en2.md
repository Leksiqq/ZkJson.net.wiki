**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# ZkAction enum

The elements correspond to options for updating data in `ZooKeeper`.
### Elements

- `Replase` - if there is a given subtree in `ZooKeeper`, it is completely replaced with a new one, otherwise it is created. If the passed value of any node is `null`, the node is ignored.

- `Update` - for each node of the given Json object the following is performed:
1. if this node is terminal and is present in `ZooKeeper`, and the passed value is not `null` - its value is updated;
1. if this node is present in `ZooKeeper`, and the passed value is `null` - the node is deleted;
1. if this node is not in `ZooKeeper`, the exception `org.apache.zookeeper.KeeperException.NoNodeException` is raised.
1. if this node is an array, an exception [ZkJsonException](ZkJsonException-en2) is raised with `HResult == ZkJsonException.CannotUpdateArray`.

**Previously:** ([ZkJsonSerializer](ZkJsonSerializer-en2)) **Start:** ([Overview](Overview2)) **Next:** ([ZkStub](ZkStub-en2))