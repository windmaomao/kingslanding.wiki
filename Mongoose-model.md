At Kingslanding each model refers to a module. For instance, the following `Blog` schema is stored in `blogs.js` where schema is defined in `fields` section as a [Mongoose](http://mongoosejs.com) schema object.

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

Mongoose schema supports quite a few options. Just to name a few, 

* `collection` specifies the mongo database collection name
* `createdAt` and `updatedAt` datetime can be automatically attached with option `timestamps`

Since Mongoose allows you to have fields indexed, Kingslanding put their definition under `indexes` section. Of course Mongoose has a lot to offer, for complete definition on `fields`, `options`, `methods`, `indexes` and `virtuals`, please refer to Mongoose [Guide](http://mongoosejs.com/docs/guide.html).
