# Nouns

- Coordinator. This is redis, or some other coordination routine. Pubsub etc
- TimeSteppingModel. This represents the model. It has Coordinates, MetaData, State.
- Serializer: How to serialize the arrays to be communicated
- Communicator. This is some communication layer. Just REDIS for now, but pyarrow should be good. Also a FileSystem layer would be good
