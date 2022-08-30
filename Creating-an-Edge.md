An edge is what relates two nodes together. In this Wiki page our goal will be relating one or many  MeasurementEntry's to a Electric Meter. In short the Electric Meter can have multiple measurements. 

1. First it is important to see if the ontology has an existing relationship.

![image](uploads/08e94c032870cce07ccdd2bdfe8d52e5/image.png)

In this example there is not.

The ontology itself can be modified in [Protege](https://protege.stanford.edu/), in this case updating DIAMOND, or a metatype relationship can be established in DeepLynx. In this case, the assumption will be that DeepLynx is the path we will take.

2. Second is to create a relationship type.


![image](uploads/383a1d9ee659ca5d531604f92fedca87/image.png)


![image](uploads/8b9baca88e6dd69bec8a13d63cba8734/image.png)


3. Third is relating that relation type to two metatypes


![image](uploads/3fd959b47cd48bdd6f48509e0d9b315f/image.png)'


![image](uploads/1bb215b41070bf19e2556eb955839576/image.png)

4. Now we create the edge between one of our Electric Meter nodes and one of our MeasurementEntry nodes

![image](uploads/c43b2293c07ad6e8028d472d9bb3c2b7/image.png)