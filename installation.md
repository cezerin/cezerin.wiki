- [Ubuntu 16.04](#ubuntu)
- [Docker](#docker)

## <a name="ubuntu"></a>Ubuntu 16.04

#### Installing NodeJS
```shell
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm update -g
```

#### Installing MongoDB
```shell
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
```

#### Installing PM2
```shell
sudo npm install pm2 -g
pm2 startup
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u ubuntu --hp /home/ubuntu
```

#### Installing Project
```shell
sudo mkdir /var/www
sudo chown <username>:<username> /var/www
cd /var/www
git clone https://github.com/cezerin/cezerin
cd /var/www/cezerin
```
open **config/server.js** and change
- jwtSecretKey - generate random key
- cookieSecretKey - generate random key
- mongodbServerUrl

```shell
npm install
npm run build
pm2 start app.json && pm2 save
```

#### Installing Nginx
```shell
sudo apt install nginx
```

#### Add default data (MongoDB)
```js
db.pages.insertMany([
  {slug: '', meta_title: 'Home', enabled: true, is_system: true},
  {slug: 'checkout', meta_title: 'Checkout', enabled: true, is_system: true},
  {slug: 'checkout-success', meta_title: 'Thank You!', enabled: true, is_system: true},
  {slug: 'cart', meta_title: 'Cart', enabled: true, is_system: true},
  {slug: 'login', meta_title: 'Login', enabled: true, is_system: true},
  {slug: 'logout', meta_title: 'Logout', enabled: true, is_system: true},
  {slug: 'register', meta_title: 'Register', enabled: true, is_system: true},
  {slug: 'account', meta_title: 'Account', enabled: true, is_system: true}
])

db.tokens.insert({
  is_revoked: false,
  date_created: new Date(),
  expiration: 60,
  name: 'Owner',
  email: 'email@domain.com',
  scopes: ['admin']  
})

db.emailSettings.insert({
  host: 'smtp.domain.com',
  port: 465,
  user: '',
  pass: '',
  from_name: 'Store',
  from_address: 'email@domain.com'
})

db.settings.insert({
  domain: 'https://domain.com',
  logo_file: null,
  language: 'en',
  currency_code: 'USD',
  currency_symbol: '$',
  currency_format: '${amount}',
  thousand_separator: ',',
  decimal_separator: '.',
  decimal_number: 2,
  timezone: 'Asia/Singapore',
  date_format: 'MMMM D, YYYY',
  time_format: 'h:mm a',
  default_shipping_country: 'SG',
  default_shipping_state: '',
  default_shipping_city: '',
  default_product_sorting: 'stock_status,price,position',
  weight_unit: 'kg',
  length_unit: 'cm',
  hide_billing_address: false
})
```

#### Add Indexes (MongoDB)

```js
db.pages.createIndex({ enabled: 1 })
db.pages.createIndex({ slug: 1 })

db.productCategories.createIndex({ enabled: 1 })
db.productCategories.createIndex({ slug: 1 })

db.products.createIndex({ slug: 1 })
db.products.createIndex({ enabled: 1 })
db.products.createIndex({ category_id: 1 })
db.products.createIndex({ sku: 1 })
db.products.createIndex({'attributes.name' : 1, 'attributes.value' : 1})
db.products.createIndex({
  'name': 'text',
  'description': 'text'
  }, { default_language: 'english', name: 'textIndex' })

db.customers.createIndex({ group_id: 1 })
db.customers.createIndex({ email: 1 })
db.customers.createIndex({ mobile: 1 })
db.customers.createIndex({
  'full_name': 'text',
  'addresses.address1': 'text'
  }, { default_language: 'english', name: 'textIndex' })

db.orders.createIndex({ draft: 1 })
db.orders.createIndex({ number: 1 })
db.orders.createIndex({ customer_id: 1 })
db.orders.createIndex({ email: 1 })
db.orders.createIndex({ mobile: 1 })
db.orders.createIndex({
  'shipping_address.full_name': 'text',
  'shipping_address.address1': 'text'
  }, { default_language: 'english', name: 'textIndex' })
```


## <a name="docker"></a>Docker
*soon*
