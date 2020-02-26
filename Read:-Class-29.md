## Component composition

- What is Composition? 

In React, composition is a natural pattern of the component model. 
It's how we build components from other components, of varying complexity and specialization through props. 
Depending on how generalized these components are, they can be used in building many other components



- The simplest way to compose React components is to follow these rules:
 1. Divide components into stateful “containers” and stateless “presenters”.
 2. Pass functions (“callbacks”) that change the container state as props to children.
 3. If two components need access to the same state, move the state into their common parent.

