Kingslanding uses [Mongoose](http://mongoosejs.com) for schema definition and model creation.

`blog.js` (copied from Mongoose [documentation](http://mongoosejs.com/docs/guide.html))
```

var mongoose = require('mongoose');
var Schema = mongoose.Schema;

module.exports = {
  title:  String,
  author: String,
  body:   String,
  comments: [{ body: String, date: Date }],
  date: { type: Date, default: Date.now },
  hidden: Boolean,
  meta: {
    votes: Number,
    favs:  Number
  }
};

```
