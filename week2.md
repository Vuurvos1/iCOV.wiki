# Week 2:

## The data

This week I decided to plot the dataset given by iCov in a network graph to better visualize what is in the dataset and how the relations look. See the live version [here](https://measly-substance.surge.sh/).

![Test network graph](./img/networkgraphTest.png 'Network graph')

in this visualization, you can click on each dot and it will show all information inside this dot.

### New data insights

#### Nodes

Nodes can be split into a few main categories:

- People
- Companys
- Real estate
- Flags

#### Edges

The edges dataset contains all the information on how the Nodes from the _Node_ dataset are connected. This can be done using the `fromNodeKey` and the `toNodeKey` variables. These keys can then be found in the _Nodes_ dataset.

#### ANB

This dataset doesn't add too much extra information compared to the _Nodes_ and _Edges_ dataset so I won't be using it.

## Designing

Our idea is to restructure the current data into a timeline for the person you searched for. In this timeline, you will be able to see the history of the person like when did certain relations ships start or during what period the person worked at a certain company, the more important events will be highlighted. You then will be able to click on each event to see all underlying connections of an event (for now this is a network graph).

**Timeline** \
<img src="./img/v1app01.png" alt="Timeline overview" width="300"/>

**Highlighted card** \
<img src="./img/v1app02.png" alt="Timeline item" width="300"/>
