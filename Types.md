
```
{
    id: 'page',
    slug: { singular: 'page', plural: 'pages' },
    label: { singular: 'Pages, plural: 'Pages' },
    single: false,
    attributes: [
      ...
    ]
  }
```

## id

The identifier for the type.

## slug

The slug is used in urls. It is defined in both singular and plural form. This allows for urls that read in either tense being unique.

## label

The label is shown on the ui. It is defined in both singular and plural form.

## single

The single option indicates if the type is a single type. Single types do have a lists so you only get one of them for the project.

## attributes

Attributes define the types fields. See <> for how to configure attributes.