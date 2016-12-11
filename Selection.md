```WrappingCollection``` also supports selection capabilities with various selection modes. The selection is persisted at the view models' level and at the model's because *Model* itself has no such property. There could be different presentations for the same data source, at different screens and each one of them has to manage its own selection.
To make use of this capability simply create new instance of ```WrappingCollection.WithSelection```:

```
            var wc = new WrappingCollection.WithSelection(SelectionMode.ZeroOrMore)
            {
                FactoryMethod =
                    o =>
                        _viewModelCreatorService.CreateViewModel<IWarehouseItem, WarehouseItemViewModel>(
                            (IWarehouseItem) o)
            }.WithSource(_dataService.WarehouseItems);
```

There are several selection modes and ```WrappingCollection.WithSelection``` manages the consistency internally.
It also makes sure to update the correspondent property of the respective model wrapper if such property is defined.