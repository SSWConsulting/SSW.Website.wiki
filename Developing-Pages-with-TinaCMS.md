# Creating New Route Templates

**Note:** This is documentation meant for developers when creating a new collection in TinaCMS. If you are a non-dev, you can create an issue to create a new page template. 

## Workflow

1. First, create a new file in the `.tina/collections` directory (can be a `.ts` file or `.tsx` file depending on if you plan to write inline JSX)
2. Now create the schema with the below template, replacing the placeholder values:

```ts
import type { Collection } from "tinacms";
import * as Schemas from "../../components/blocks";
import { seoSchema } from "../../components/util/seo";

export const {{ UNIQUE_NAME_HERE }}Schema: Collection = {
  label: "{{ LABEL_HERE }}",
  name: "{{ UNIQUE_NAME_HERE }}",
  format: "mdx",
  path: "content/{{ UNIQUE_NAME_HERE }}",
  ui: {
    router: ({ document }) => {
      return `/{{ UNIQUE_NAME_HERE }}/${document._sys.filename}`;
    },
  },
  fields: [
    // @ts-expect-error no valid type for this schema yet
    seoSchema,
    {
      type: "rich-text",
      name: "_body",
      label: "Body",
      templates: [...Schemas.pageBlocks],
    },
  ]
```

For more information on fields and field types, visit https://tina.io/docs/reference/fields/.

3. Then import the previously defined schema variable in the `.tina/config.tsx` file, and add it to the collections array. The order of the schema variables in this array is very important, as this is the order that the collections show up in the TinaCMS sidebar. 

4. After this, to ensure that our pages are receiving the correct data, we must create a custom GraphQL query. Add the following template to the `.tina/queries/queries.gql` file, replacing {{ UNIQUE_NAME_HERE }} with the value of the `"name"` field in the schema object defined in step 2:

```graphql
query {{ UNIQUE_NAME_HERE }}ContentQuery($relativePath: String!) {
  ...LayoutQueryFragment
  events(relativePath: $relativePath) {
    ...{{ UNIQUE_NAME_HERE (except capitalise the first letter) }}Parts
  }
}
```

5.  