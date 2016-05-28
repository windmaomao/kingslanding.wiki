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


Once the model is given, we can simply ask Kingslanding to load the model when it launches by simply adding `blog` under the `routes` section of config files. By default, if no options is given, it'll use a blueprint process which in turn look for the `blog.js` under `model` path.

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

Moreover, once the model is fully loaded, you can refer to it from other places using global variable `Blog`, the first letter is in upper case to indicate it's a Mongoose model object.

```

    Blog.find();

```

Kingslanding also keep the list of loaded models in `server.models` associative array in functions that you can hold of variable `server`, in that case you can also do the following if global variable is not a good option to you.

```

    server.models.blog.find();

```

Mongoose [model](http://mongoosejs.com/docs/models.html) is a very useful in terms of finding, updating and removing records in database collection. Please refer to documentation for more usage. 