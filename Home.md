# nnjson

# Installation

npm i --save nnjson

## In Node.js

var user = {
  name: 'Nomura Nori',
  age: '36',
  school_id: null,
  posts: [{
    title: 'node package',
    content: 'you can remove null fields in json object using nnjson',
    photo_id: 123,
  },{
    title: 'node package',
    content: 'you can remove null fields in json object using nnjson',
    photo_id: null,
  },
  ]
}

var newUser = nnjson.removeNull(user);

console.log (newUser)
## result 
var user = {
  name: 'Nomura Nori',
  age: '36',
  school_id: null,
  posts: [{
    title: 'node package',
    content: 'you can remove null fields in json object using nnjson'
  },{
    title: 'node package',
    content: 'you can remove null fields in json object using nnjson'
  },
  ]
}