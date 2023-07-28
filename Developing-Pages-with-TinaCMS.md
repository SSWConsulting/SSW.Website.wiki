# Creating New Route Templates

**Note:** This is documentation meant for developers when creating a new collection in TinaCMS. If you are a non-dev, you can create an issue to create a new page template. 

## Workflow

1. First, create a new file in the `.tina/collections` directory (can be a `.ts` file or `.tsx` file depending on if you plan to write inline JSX)
2. Now create the schema with the below template:

```ts
import type { Collection } from "tinacms";
import * as Schemas from "../../components/blocks";
import { seoSchema } from "../../components/util/seo";

export const eventsSchema: Collection = {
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