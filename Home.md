The purpose of this package is to provide building blocks for creating reliable and clean client-side applications.
This package focuses on the *View Model* layer of the *MVVM* pattern.

The two main classes that ship with the package are
```ObjectViewModel``` which represents a single model wrapper and
```WrappingCollection``` which represents a collection of model wrappers.

The latter provides various facilities such as underlying data source observation, selection and transformation into collection view with filtering and sorting capabilities.

The typical usage for a ```WrappingCollection``` would be like below:

```
        public WarehouseItemsViewModel(
            IDataService dataService,
            IViewModelCreatorService viewModelCreatorService)
        {
            _dataService = dataService;
            _viewModelCreatorService = viewModelCreatorService;
        }

        private ICollectionView _warehouseItems;
        public IEnumerable WarehouseItems
        {
            get { return _warehouseItems ?? (_warehouseItems = CreateWarehouseItems()); }
        }

        private ICollectionView CreateWarehouseItems()
        {
            var wc = new WrappingCollection
            {
                FactoryMethod =
                    o =>
                        _viewModelCreatorService.CreateViewModel<IWarehouseItem, WarehouseItemViewModel>(
                            (IWarehouseItem) o)
            }.WithSource(_dataService.WarehouseItems);

            return wc.AsView();
        }
```

Let's analyze the lines of code to understand better how ```WrappingCollection``` works:

```
            var wc = new WrappingCollection
            {
                FactoryMethod =
                    o =>
                        _viewModelCreatorService.CreateViewModel<IWarehouseItem, WarehouseItemViewModel>(
                            (IWarehouseItem) o)
            }.WithSource(_dataService.WarehouseItems);
```

Here we declare a new instance of ```WrappingCollection``` to expose it to the *View* layer. The collection is exposed by interface, either by ```IEnumerable``` or by ```ICollectionView``` when a collection view is needed.
Addtionally we provide a data source which is an observable collection of models to be displayed in the *View* layer. On our case it's the ```_dataService.WarehouseItems``` property. You can add as many sources as you like.
Finally if a model should be displayed using some kine of wrapper we can provide a mapping method ```FactoryMethod``` which guides the ```WrappingCollection``` how to create new model wrapper instances in the runtime.

```
return wc.AsView();
```
The ```WrappingCollection``` also supports exposing as a collection view for advanced UI manipulations. The returning interface is ```ICollectionView``` in this case.

```WrappingCollection``` observes all changes in the underlying data source(s) and updates the wrappers' collection accordingly.
It uses weak references internally to avoid potential memory leaks.