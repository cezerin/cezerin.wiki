# Installation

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
  {slug: 'forgot-password', meta_title: 'Forgot password', enabled: true, is_system: true},
  {slug: 'account', meta_title: 'Account', enabled: true, is_system: true},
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
  length_unit: 'cm'
})
```

#### Add Indexes (MongoDB)

```js
db.products.createIndex({ slug: 1 })
db.productCategories.createIndex({ slug: 1 })
db.pages.createIndex({ slug: 1 })

db.products.createIndex({
  'name': 'text',
  'description': 'text',
  'attributes': 'text',
  'sku': 'text',
  'code': 'text'
  }, { default_language: 'english', name: 'textIndex' })

db.customers.createIndex({
  'note': 'text',
  'mobile': 'text',
  'full_name': 'text',
  'tags': 'text',
  'social_accounts': 'text',
  'addresses.address1': 'text',
  'addresses.address2': 'text',
  'addresses.city': 'text',
  'addresses.country': 'text',
  'addresses.state': 'text',
  'addresses.phone': 'text',
  'addresses.zip': 'text',
  'addresses.full_name': 'text',
  'addresses.company': 'text',
  'addresses.tax_number': 'text'
  }, { default_language: 'english', name: 'textIndex' })

db.orders.createIndex({
  'note': 'text',
  'comments': 'text',
  'tags': 'text',
  'billing_address.address1': 'text',
  'billing_address.address2': 'text',
  'billing_address.city': 'text',
  'billing_address.phone': 'text',
  'billing_address.full_name': 'text',
  'billing_address.company': 'text',
  'shipping_address.address1': 'text',
  'shipping_address.address2': 'text',
  'shipping_address.city': 'text',
  'shipping_address.phone': 'text',
  'shipping_address.full_name': 'text',
  'shipping_address.company': 'text'
  }, { default_language: 'english', name: 'textIndex' })
```


## <a name="docker"></a>Docker
*soon*
