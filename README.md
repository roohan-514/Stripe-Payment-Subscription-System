# 💳 Stripe Payment & Subscription System

A robust, production-ready payment and subscription management system fully integrated with Stripe API. This system handles one-time payments, recurring billing, subscription management, and comprehensive webhook handling for seamless transactions.

## 🛠️ Tech Stack
- **Node.js** - Backend runtime
- **Express.js** - Web framework
- **Stripe API** - Payment processing
- **MongoDB** - NoSQL database
- **JWT** - Authentication
- **Redis** - Caching & session management

## 📋 Features
✅ One-time credit/debit card payments
✅ Recurring subscription billing
✅ Multiple pricing plans
✅ Customer management dashboard
✅ Invoice generation & tracking
✅ Payment history & analytics
✅ Webhook integration for real-time updates
✅ Refund processing
✅ Payment retry logic
✅ Tax calculation
✅ Discount/coupon management
✅ Email receipts & notifications
✅ PCI DSS compliance
✅ 3D Secure authentication

## 📁 Project Structure
```
Stripe-Payment-Subscription-System/
├── README.md
├── package.json
├── .env.example
├── server.js
├── config/
│   ├── database.js
│   ├── stripe.js
│   └── constants.js
├── routes/
│   ├── payments.js
│   ├── subscriptions.js
│   ├── webhooks.js
│   ├── customers.js
│   └── invoices.js
├── controllers/
│   ├── paymentController.js
│   ├── subscriptionController.js
│   ├── webhookController.js
│   └── customerController.js
├── models/
│   ├── Customer.js
│   ├── Payment.js
│   ├── Subscription.js
│   └── Invoice.js
├── middleware/
│   ├── auth.js
│   ├── errorHandler.js
│   └── validation.js
├── utils/
│   ├── email.js
│   ├── helpers.js
│   └── logger.js
└── tests/
    ├── payment.test.js
    ├── subscription.test.js
    └── webhook.test.js
```

## 🚀 Installation

### Prerequisites
- Node.js 16.x or higher
- MongoDB 4.4+
- Stripe account (get one at [stripe.com](https://stripe.com))
- npm or yarn

### Step 1: Clone Repository
```bash
git clone https://github.com/roohan-514/Stripe-Payment-Subscription-System.git
cd Stripe-Payment-Subscription-System
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Environment Configuration
```bash
cp .env.example .env
```

Edit `.env` with your credentials:
```env
# Stripe Keys
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Database
MONGODB_URI=mongodb://localhost:27017/stripe-payments
DATABASE_NAME=stripe-payments

# Server
PORT=5000
NODE_ENV=development
BASE_URL=http://localhost:5000

# JWT
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRE=30d
```

## 📦 Dependencies
```json
{
  "express": "^4.18.2",
  "stripe": "^13.3.0",
  "mongoose": "^7.2.0",
  "dotenv": "^16.0.3",
  "jsonwebtoken": "^9.0.0",
  "bcryptjs": "^2.4.3",
  "cors": "^2.8.5",
  "helmet": "^7.0.0",
  "joi": "^17.9.2",
  "nodemailer": "^6.9.4",
  "axios": "^1.4.0",
  "redis": "^4.6.7"
}
```

## 🎯 Quick Start

### 1. Start MongoDB
```bash
# Local MongoDB
mongod

# Or use MongoDB Atlas (cloud)
```

### 2. Start the Server
```bash
npm run dev
```

Server will run on: `http://localhost:5000`

### 3. Health Check
```bash
curl http://localhost:5000/api/health
```

## 💳 API Endpoints

### Payments
```bash
# Create Payment Intent
POST /api/payments/create-intent
{
  "amount": 9999,
  "currency": "usd",
  "customer_id": "cus_xxx",
  "description": "Product Purchase"
}

# List Payments
GET /api/payments

# Get Payment Details
GET /api/payments/:id

# Refund Payment
POST /api/payments/:id/refund
```

### Subscriptions
```bash
# Create Subscription
POST /api/subscriptions
{
  "customer_id": "cus_xxx",
  "price_id": "price_xxx",
  "automatic_tax": true
}

# List Subscriptions
GET /api/subscriptions

# Cancel Subscription
POST /api/subscriptions/:id/cancel

# Update Subscription
PATCH /api/subscriptions/:id
{
  "price_id": "price_xxx"
}
```

### Customers
```bash
# Create Customer
POST /api/customers
{
  "email": "customer@example.com",
  "name": "John Doe"
}

# Get Customer
GET /api/customers/:id

# Update Customer
PATCH /api/customers/:id

# Delete Customer
DELETE /api/customers/:id
```

### Invoices
```bash
# List Invoices
GET /api/invoices

# Get Invoice
GET /api/invoices/:id

# Download Invoice PDF
GET /api/invoices/:id/pdf

# Send Invoice Email
POST /api/invoices/:id/send
```

## 💻 Code Examples

### Create Payment Intent
```javascript
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

app.post('/api/payments/create-intent', async (req, res) => {
  try {
    const { amount, currency, customer_id } = req.body;

    const paymentIntent = await stripe.paymentIntents.create({
      amount: amount * 100, // Convert to cents
      currency,
      customer: customer_id,
      automatic_tax: { enabled: true }
    });

    res.json({ 
      success: true,
      clientSecret: paymentIntent.client_secret 
    });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});
```

### Create Subscription
```javascript
app.post('/api/subscriptions', async (req, res) => {
  try {
    const { customer_id, price_id } = req.body;

    const subscription = await stripe.subscriptions.create({
      customer: customer_id,
      items: [{ price: price_id }],
      payment_behavior: 'default_incomplete',
      expand: ['latest_invoice.payment_intent']
    });

    res.json({
      success: true,
      subscription: {
        id: subscription.id,
        status: subscription.status
      }
    });
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});
```

### Handle Webhooks
```javascript
app.post('/api/webhooks/stripe', express.raw({type: 'application/json'}), async (req, res) => {
  const sig = req.headers['stripe-signature'];
  
  try {
    const event = stripe.webhooks.constructEvent(
      req.body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET
    );

    switch(event.type) {
      case 'payment_intent.succeeded':
        console.log('✅ Payment successful:', event.data.object.id);
        break;
      case 'invoice.payment_failed':
        console.log('❌ Invoice payment failed');
        break;
      case 'customer.subscription.deleted':
        console.log('🚫 Subscription canceled');
        break;
    }

    res.json({received: true});
  } catch (error) {
    res.status(400).send(`Webhook Error: ${error.message}`);
  }
});
```

## 📊 Testing

### Run Tests
```bash
npm test

# With coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

## 🔐 Security Best Practices
✅ Never expose Stripe secret keys
✅ Use environment variables for sensitive data
✅ Validate all webhook signatures
✅ Implement rate limiting
✅ Use HTTPS in production
✅ Sanitize user inputs
✅ Implement idempotency keys
✅ Store sensitive data encrypted
✅ Use JWT with short expiration

## 🚀 Deployment

### Heroku
```bash
heroku create your-app-name
heroku config:set STRIPE_SECRET_KEY=sk_...
git push heroku main
```

### Docker
```bash
docker build -t stripe-payment-system .
docker run -p 5000:5000 -e STRIPE_SECRET_KEY=sk_... stripe-payment-system
```

### Production Checklist
- [ ] Use HTTPS/SSL certificates
- [ ] Set NODE_ENV=production
- [ ] Configure Stripe webhook URL
- [ ] Set up error logging (Sentry, etc.)
- [ ] Configure rate limiting
- [ ] Enable database backups
- [ ] Set up monitoring and alerts
- [ ] Configure CI/CD pipeline

## 📈 Features by Plan

| Feature | Starter | Professional | Enterprise |
|---------|---------|--------------|-----------|
| One-time payments | ✅ | ✅ | ✅ |
| Subscriptions | ✅ | ✅ | ✅ |
| Invoicing | ✅ | ✅ | ✅ |
| API Access | ✅ | ✅ | ✅ |
| Webhooks | ✅ | ✅ | ✅ |
| Advanced Analytics | ❌ | ✅ | ✅ |
| Priority Support | ❌ | ✅ | ✅ |
| Custom Integration | ❌ | ❌ | ✅ |

## 🐛 Troubleshooting

### Issue: Webhook Not Receiving Events
```bash
# Verify webhook URL in Stripe Dashboard
# Check logs: npm run logs
# Ensure endpoint is publicly accessible
```

### Issue: Payment Intent Creation Failed
```javascript
// Check error message
// Verify customer exists
// Ensure amount > 50 cents
```

### Issue: MongoDB Connection Error
```bash
# Verify MongoDB is running
mongod --version
```

## 📚 Documentation
- [Stripe API Docs](https://stripe.com/docs/api)
- [Stripe Testing](https://stripe.com/docs/testing)
- [Webhook Events](https://stripe.com/docs/api/events)

## 🤝 Contributing
Contributions welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md)

## 📄 License
MIT License - See [LICENSE](LICENSE) file

## 📧 Support
- **Issues**: [GitHub Issues](https://github.com/roohan-514/Stripe-Payment-Subscription-System/issues)
- **Stripe Support**: [support.stripe.com](https://support.stripe.com)

## 🎯 Future Enhancements
- [ ] Subscription pause/resume
- [ ] Payment method tokenization
- [ ] Multi-currency support
- [ ] Advanced reporting dashboards
- [ ] Usage-based billing
- [ ] Revenue recognition
- [ ] Dunning management
- [ ] Chargeback handling

---

**Status**: 🚀 Production Ready

**Last Updated**: 2024

**Maintained By**: [@roohan-514](https://github.com/roohan-514)
