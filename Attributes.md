
```
attributes: [
    { name: 'name', label: 'Name', id: true, control: 'whppt-text' },
    { name: 'content', label: 'Content', control: 'whppt-markdown-preview' },
    { name: 'map', label: 'Map', dimensions: { width: 800, height: 600 }, control: 'whppt-image' },
    { name: 'images', label: 'Images', dimensions: { width: 800, height: 600 }, control: 'whppt-image-set' }
]
```

## name

The name of the attribute. This will correspond to a field in the database and once set any changes will require data migration. Should be unique per type.

## label

The label is what is displayed on the UI.

## id

The id options indicates the field to use identify the type in a list. Single types do not need an id.

## control

The control to use to render the field. In the UI this is the component that presents the data. In the Graph this is used to determine the argument and result types.
