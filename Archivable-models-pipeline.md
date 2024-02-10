## What are archivable models?

As we work with models representing sales and products, it's essential to preserve historical data. So, instead of completely purging the data, when the user clicks the delete button, we should only hide it from them. This will allow us to allow users to hide old products from their view, without data corruption.

## How to delete/archive those models?

If the product doesn't have any sales yet, we should just delete it, otherwise, we should archive it.

## Service object description