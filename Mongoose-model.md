Kingslanding uses [Mongoose](http://mongoosejs.com) for schema definition and model creation.

The following `Blog` schema stored as a module in `blogs.js` where fields schema is specified in `fields` section. Mongoose supports model options which can be specified in `options` section.

```

var mongoose = require('mongoose');
var Schema = mongoose.Schema;

module.exports = {
    fields: {
        title: { type: String },
    },
    options: {
        collection: 'blog',
        versionKey: false,
        timestamps: {},
        runValidators: false
    },
    methods: {},
    indexes: {
        title: true
    },
    virtuals: {}
};

```

Each schema is associated with a mongo database collection, therefore you can specify the collection name in key `collection`. If you want to add `createdAt` and `updatedAt` datetime field, you can also add a key `timestamps`. In order to add an index to speed up collection access, you can add a field name under `indexes`.

For complete definition on `fields`, `options`, `methods`, `indexes` and `virtuals`, please refer to Mongoose [Guide](http://mongoosejs.com/docs/guide.html).

