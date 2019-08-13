## create_entity() accepts entity properties

## get rid of entity_set

Current:

```python
data = client.entity_sets.Releases.get_entities().select('releaseId,releaseName,releaseType').execute()
```

Proposed:

```python
data = client.Releases.select('releaseId,releaseName,releaseType').execute()
```

## get rid of functions

## entity set proxy is callable and returns entity (get rid of get_entity)

## entity set proxy acts as a request (get rid of get_entities)