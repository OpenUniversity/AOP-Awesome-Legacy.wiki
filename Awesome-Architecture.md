# Discussing the Awesome Architecture
* [Discussing the Aspect Mechanism's Manifest](#discussing-the-aspect-mechanisms-manifest)
* [Discussing the Composition Specification](#discussing-the-composition-specification)
* [The User Experience](#the-user-experience)

## Discussing the Aspect Mechanism's Manifest
The purpose of this discussion is to agree on the manifest keys and values, both syntactically and semantically. Let’s first see what we currently have from the Spectackle prototype:
```
mechanism-id: validate
aspect-type: validator
granularity: method-invocation => execution(method), object-creation => execution(constructor), field-assignment => set(field)
advice-types: validate => before
exposed-jps: validate.adviceexecution.validate
```

Some observations:
1. Currently, Spectackle only knows to explore co-advising interactions. For that, the granularity and advice-types keys are used.
2. **Advice Granularity**. We assume that each advice type indicated in advice-types may be applied at each jp kind in the granularity. For instance, validate is applicable for execution(method), execution(constructor), and set(field). This seems to be imprecise since the existence of a particular jp kind in granularity means that an advice belonging to the mechanism may be applied there but not necessarily ALL of them.
3. aspect-type is currently not used.
4. **exposed-jps** is also not used.
5. Granularity. Do we need the abstract form?

Discussing **Advice Granularity**:  
A possible solution: to indicate the granularity separately for each type of advice. For example, validate will have the granularity as indicated, yet cleanup (advice just invented) may be applied only at execution(method) join points. It seems that semantically this way is much more precise. Syntax. Listing some options: 1) a separate granularity entry for each advice. Cons: redundancy, e.g., in AspectJ and COOL where all advice may be applied at each join point in the granularity 2) extend the granularity syntax to include advice exceptions. That is, if nothing is indicated next to the jp kind (as it is now) then all advice may be applied. If the user indicated, e.g., [+adv1, adv2], this means that only adv1 and adv2 may be applied at this jp. If [-adv1,adv2] is indicated, then all advice excluding adv1 and adv2 may be applied.

Option 2 is chosen. The exact syntax may be changed. I think in Comprendo we had this case. Also, I think in COOL we missed some advice. Anyway, we need to have some examples to see how this looks like. Probably there are more options.

Discussing **exposed-jps**

This key denotes the kind of join points that a mechanism exposes from its aspects. Validate has the following entry:
```
exposed-jps: validate.adviceexecution.validate
```

which means that the mechanism **validate** exposes from its aspects the join points of kind **adviceexecution** named **validate**. Similarly, COOL may expose these join points from its coordinators:
```
exposed-jps: cool.adviceexecution.lock, cool.adviceexecution.unlock, cool.set(field).condition, 
cool.get(field).condition, cool.set(field).ordinary, cool.get(field).ordinary, cool.set(field).target, cool.get(field).target
```

Note the naming convention <mechanism_id>.<jp_kind>.<jp_refinement>.

**How this key will be used?** This key allows to control foreign advising. A mechanism declares the join points that are exposed to others, while preserving a more fine-grained and domain-specific join point model. Having that, we are now able to set the visibility, i.e., which of the exposed join points are visible to which mechanism. We can also define advisability, i.e., which types of advice may each mechanism apply at a visible join point.

Let's have an example. Consider the above-mentioned exposed join points of COOL. Suppose we would like to prevent AspectJ from seeing all COOL's set(field) join points. We may declare the following:
```
restrict-visibility OF aspectj AT cool.set(field).condition, cool.set(field).ordinary, cool.set(field).target
```

Note the unusual key syntax. Another option is restrict-visibility-aspectj or perhaps including aspectj in the value part. In any case, this tells that AspectJ cannot see these join points. We may also restrict the advisability of AspectJ, with respect, e.g., to COOL's advice:
```
restrict-advisability OF aspectj.around AT cool.adviceexecution.lock, cool.adviceexecution.unlock
```


**Important**: the last two declarations probably belong to the composition specification and not the an individual manifest.

Now, lets try to come up with a proposal for a first aspect mechanism's manifest:
```
mechanism-id: validate
aspect-type: validator
granularity: execution(method), execution(constructor), set(field)
advice-types: validate => before
```

Notes:
* abstract join points are removed from granularity

## Discussing the Composition Specification
After the previous discussion we have the following draft:
```
before-advice-order: validate.validate, cool.lock, aspectj.before
after-advice-order: aspectj.after, cool.unlock
restrict-visibility OF aspectj AT cool.set(field).condition, cool.set(field).ordinary, cool.set(field).target
restrict-advisability OF aspectj.around AT cool.adviceexecution.lock, cool.adviceexecution.unlock
```

## The User Experience
Xtext?