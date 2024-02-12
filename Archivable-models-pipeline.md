## What are archivable models?

As we work with models representing sales and products, it's essential to preserve historical data. So, instead of completely purging the data, when the user clicks the delete button, we should only hide it from them. This will allow us to allow users to hide old products from their view, without data corruption.

Therefore each archived models has an `archived` field. This field has to be inherited from the `ArchiveDeleted` class for the system to work correctly. The parent class defines the archiving logic that allows you to save data from unauthorized deletion.

In case of urgent need, archived data can be restored using the `restore` method, but we recommend leaving archived records in the archive. This way you will have an additional opportunity to analyze the need for any product or material.

## How to work with archivable models?

Thanks to `ArchiveDeleted`, which has built-in managers, you can get data about archived objects. For example:
```python
Model.objects.all()  # As a standard, you get only current objects.
Model.include_archived.all()  # But if you use `include_archived`, you will get all
                              # the objects, including the archived ones.
```

### How to delete/archive those models?

If the product has no sales yet and the minimum archiving time has not come, we should just delete it, otherwise we should archive it.

The minimum archiving time is determined by each company independently, based on the methodology of its reporting. This parameter is defined when creating a company in the `min_archiving_time` field and can be changed later. If this parameter is not specified, the system sets such a period to one month.

## Service object abstraction

Archiving is determined by services of this type:
```python
class Archivator:
    id: int | None
    instance: ArchiveDeleted | None

    def act():
        # 1. get instance
        # 2. check if there are dependancies, sales and archived time
        # 3. decide to archive or delete based on the second point
```
This logic should be used for all archived models. Everything related to the object that is being deleted or archived is protected using `on_delete=models.PROTECT`. Therefore, you should not worry about the safety of the remaining data.
