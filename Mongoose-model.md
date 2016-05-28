At Kingslanding each model refers to a module. For instance, the following `Blog` schema is stored in `blog.js` where schema is defined in `fields` section as a [Mongoose](http://mongoosejs.com) schema object.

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


Once the model is given, we can simply ask Kingslanding to load the model when it launches by simply adding `blog` under the `routes` section of config files. By default, if no options for `blog` is given, it'll simply look for `blog.js` schema under `model` path and create the model accordingly.

```

var config = {
    ...
    model: '../../test/fixture',
    controller: '../../test/fixture',
    routes: {
        blog: {},
    }
};

```

Once the model is created, you can refer it from other places via a global variable `Blog` (The first letter is in upper case to indicate it's a Mongoose model object).

```

    Blog.find();

```

Kingslanding also keep the list of loaded models in an associative array `server.models` internally. In case the global variable is not a good option to you, you can access the model as

```

    server.models.blog.find();

```

Mongoose [model](http://mongoosejs.com/docs/models.html) is very useful in terms of finding, updating and removing records in database collection. For complete usage, please refer to Mongoose documentation. 