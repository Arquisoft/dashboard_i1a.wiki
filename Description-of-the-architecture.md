# Data send with Lambda Architecture
Once the systems are integrated, the data flow will be **half of a lambda architecture**. This is because the participation system sends the data to the dashboard in two different ways.

## Batch layer
The votes are persisted in the database by the participation system. While the 'live' window depends on the kafka stream, other non-instantaneous views such as the 'viewProposal' one use the database to access to this data, with the consequent loss in speed but gain in consistency and fault tolerance.

## Speed layer
The votes are also sent to the kafka system. This is a **stream processing** system that also acts as a speed layer in the lambda architecture. The format of the messages will be:
* **IdOfTheProposal;+**   for a positive vote
* **IdOfTheProposal;-**   for a negative vote

The speed layer does not have to worry about the validity of the votes because that is handled by the participation system. It just recieves the data and shows it on the 'live' window. This system is less precise but much faster.

## View layer
This system does not have a view layer that benefits from both speed and consistency, considered that it would be too complex for this system, we decided that some views will depend on the speed layer (such as the 'live' view) and others will depend on the batch layer (the 'viewProposal' view).