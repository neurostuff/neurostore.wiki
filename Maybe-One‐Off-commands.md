## Find base_studies with the same doi
```python
same_dois = BaseStudy.query.group_by(BaseStudy.doi).having(func.count(BaseStudy.doi) > 1).with_entities(BaseStudy.doi, func.array_agg(BaseStudy.id).label('id_list')).all()
```
```python
keep = []
delete = []
for doi in same_dois:
    if not len(doi[1]) == 2:
        continue
    first_id, second_id = doi[1]
    first = BaseStfor doi in same_dois:
    if not len(doi[1]) == 2:
        continue
    first_id, second_id = doi[1]
    first = BaseStudy.query.filter_by(id=first_id).one()
    second = BaseStudy.query.filter_by(id=second_id).one()
    pmid = first.pmid or second.pmid
    name = first.name or second.name
    studies = first.versions + second.versions
    first.name = name
    first.pmid = pmid
    first.versions = studies
    first.description = first.description or second.description
    first.year = first.year or second.year
    first.publication = first.publication or second.publication
    first.metadata_ = first.metadata_ or second.metadata_
    keep.append(first)
    delete.append(second)
    print(f"doi: {doi[0]}")
    print(f"name: {name}")
    print(f"pmid: {pmid}")
    print(f"studies: {studies}")
    print(f"first source:{first.versions[0].source}")udy.query.filter_by(id=first_id).one()
    second = BaseStudy.query.filter_by(id=second_id).one()
    pmid = first.pmid or second.pmid
    name = first.name or second.name
    studies = first.versions + second.versions
    first.name = name
    first.pmid = pmid
    first.versions = studies
    first.description = first.description or second.description
    first.year = first.year or second.year
    first.publication = first.publication or second.publication
    first.metadata_ = first.metadata_ or second.metadata_
    keep.append(first)
    delete.append(second)
    print(f"doi: {doi[0]}")
    print(f"name: {name}")
    print(f"pmid: {pmid}")
    print(f"studies: {studies}")
    print(f"first source:{first.versions[0].source}")
```