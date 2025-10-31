# Inovio Payment Gateway for Magento 2

A secure, PCI-compliant payment gateway extension for Magento 2 that integrates with the Inovio ArgusPay payment processing platform. Accept credit card payments directly in your Magento store with support for authorization, capture, and refund operations.

[![Magento Version](https://img.shields.io/badge/Magento-2.x-orange.svg)](https://magento.com/)
[![PHP Version](https://img.shields.io/badge/PHP-7.3%2B-blue.svg)](https://php.net/)

## Features

- **Direct Credit Card Processing** - Accept Visa, Mastercard, American Express, and Discover cards
- **Full Transaction Lifecycle** - Authorization, capture, and refund support
- **Secure Payment Processing** - PCI-compliant payment handling through Inovio gateway
- **Flexible Configuration** - 10 custom API parameter slots for advanced routing and processor-specific settings
- **Quantity Controls** - Configurable per-product quantity restrictions
- **Debug Logging** - Comprehensive transaction logging for troubleshooting
- **Multi-Store Support** - Configure different credentials per Magento store/website
- **Real-time Processing** - Immediate payment authorization and capture

## Requirements

- Magento 2.3.x or 2.4.x
- PHP 7.3 or higher
- cURL extension enabled
- Active Inovio ArgusPay merchant account
- SSL certificate (required for production)

## Installation

### For Plugin Installers

#### Step 1: Install the Module

```bash
# Navigate to your Magento root directory
cd /path/to/magento

# Create the code directory if it doesn't exist
mkdir -p app/code

# Copy the Inovio module
cp -r /path/to/Inovio app/code/

# Enable the module
php bin/magento module:enable Inovio_Extension

# Run setup upgrade
php bin/magento setup:upgrade

# Compile dependency injection
php bin/magento setup:di:compile

# Deploy static content (production mode)
php bin/magento setup:static-content:deploy -f

# Clear cache
php bin/magento cache:flush
```

#### Step 2: Configure Payment Gateway

1. Log into your Magento Admin Panel
2. Navigate to: **Stores → Configuration → Sales → Payment Methods**
3. Locate **Payment Gateway** section
4. Configure the following required fields:

   | Field | Description |
   |-------|-------------|
   | **Enabled** | Set to "Yes" to activate the payment method |
   | **Title** | Display name shown to customers at checkout (e.g., "Credit Card Payment") |
   | **Site ID** | Your Inovio merchant site identifier |
   | **API Username** | API authentication username provided by Inovio |
   | **API Password** | API authentication password provided by Inovio |
   | **API URL** | Payment gateway endpoint URL (provided by Inovio) |
   | **Product ID** | Required product identifier for transaction line items |
   | **Maximum Quantity** | Maximum quantity allowed per product (default: 99) |

5. **Optional: Configure Advanced Parameters**
   - Use API KEY/VALUE fields (1-10) for processor-specific parameters
   - Contact Inovio support for parameter requirements

6. **Enable Debug Logging** (recommended for testing)
   - Set "Debug Log" to "Yes"
   - View logs at: `var/log/system.log`

7. Click **Save Config**
8. Clear cache: **System → Cache Management → Flush Magento Cache**

#### Step 3: Test the Installation

1. Add a product to your cart
2. Proceed to checkout
3. Verify "Credit Card Payment" appears as a payment option
4. Test with a transaction (use test credentials if available)
5. Check `var/log/system.log` for transaction details

### Troubleshooting

**Payment method not showing at checkout:**
- Verify module is enabled: `php bin/magento module:status Inovio_Extension`
- Clear cache and recompile
- Check that all required configuration fields are filled

**"Something went wrong" errors:**
- Enable Debug Log in configuration
- Check `var/log/system.log` for detailed error messages
- Verify API credentials with Inovio support
- Ensure API URL is correct and accessible

**SSL/Connection errors:**
- Verify your server can make outbound HTTPS connections
- Check firewall rules allow connections to payment gateway
- Test cURL connectivity: `curl -I <api_url>`

**Transaction declined:**
- Review response codes in debug log
- Verify card details are correct
- Check with card issuer for decline reasons
- Contact Inovio support if issue persists

## For Developer Maintainers

### Development Setup

```bash
# Clone the repository
git clone <repository-url>
cd Magento2

# Install in Magento development environment
ln -s $(pwd)/Inovio /path/to/magento/app/code/Inovio

# Enable developer mode
php bin/magento deploy:mode:set developer

# Enable module and compile
php bin/magento module:enable Inovio_Extension
php bin/magento setup:upgrade
php bin/magento setup:di:compile
```

### Module Architecture

```
Inovio/Extension/
├── Model/
│   ├── Core/
│   │   ├── Connection.php       # cURL-based HTTP client for API calls
│   │   ├── Processor.php        # Payment operation processor (maps to API actions)
│   │   └── ServiceConfig.php    # API configuration and request management
│   ├── Extension.php            # Main payment method (extends Magento\Payment\Model\Method\Cc)
│   ├── config.php               # Configuration helper
│   ├── Chargetypes.php          # Charge type definitions
│   └── PaymentInformationManagement.php  # Payment info interface
├── etc/
│   ├── module.xml               # Module declaration and dependencies
│   ├── config.xml               # Default configuration values
│   ├── payment.xml              # Payment method registration
│   ├── di.xml                   # Dependency injection configuration
│   └── adminhtml/
│       └── system.xml           # Admin configuration form definition
└── view/frontend/
    ├── layout/
    │   └── checkout_index_index.xml  # Checkout layout
    ├── web/
    │   ├── js/                  # Knockout.js payment components
    │   └── template/            # HTML templates
    └── requirejs-config.js      # RequireJS module mapping
```

### Payment Processing Flow

1. **Checkout Submission**
   - Customer enters credit card details in checkout form
   - Frontend validation via Knockout.js components
   - Data posted to Magento payment processing

2. **Authorization & Capture** (`Model/Extension.php::capture()`)
   ```
   capture() method:
   ├── Validates merchant credentials (_merchantAuthenticate)
   ├── Checks quantity restrictions (restrictQuantity)
   ├── Builds request payload
   │   ├── Gateway credentials (_setGatewayInformation)
   │   ├── Payment data (_prepareRequestData)
   │   ├── Product line items (getProductIds)
   │   └── Custom parameters (getAdvaceparam)
   ├── Calls API via Processor->authAndCapture()
   └── Handles response and updates order
   ```

3. **API Communication**
   - `ServiceConfig` assembles request parameters
   - `Connection` executes cURL POST to gateway
   - `Processor` maps method names to API actions
   - Response parsed and returned as JSON object

### Key API Actions

| Method | API Action | Purpose |
|--------|------------|---------|
| `authenticate()` | `TESTAUTH` | Validate merchant credentials |
| `serviceAvailability()` | `TESTGW` | Check gateway availability |
| `authorization()` | `CCAUTHORIZE` | Authorize funds only |
| `authAndCapture()` | `CCAUTHCAP` | Authorize and capture in one step |
| `ccReverse()` | `CCREVERSE` | Void or refund transaction |
| `ccCapture()` | `CCCAPTURE` | Capture previously authorized funds |

### Extending the Module

#### Adding New Payment Operations

1. Add method to `Model/Core/Processor.php`:
```php
private function myNewOperation()
{
    $this->_requestParams['request_action'] = 'NEWACTION';
    $response = $this->serviceConfig->executeCall($this->_requestParams);
    return $this->serviceConfig->filterResponse($response, []);
}
```

2. Add wrapper in `Model/Extension.php` if needed for Magento payment interface

#### Adding Configuration Fields

1. Define field in `etc/adminhtml/system.xml`:
```xml
<field id="my_field" translate="label" type="text" sortOrder="999">
    <label>My Custom Field</label>
    <config_path>payment/inovio_extension/my_field</config_path>
</field>
```

2. Set default in `etc/config.xml`:
```xml
<my_field>default_value</my_field>
```

3. Access in code:
```php
$value = $this->config->getPaymentConfigData('my_field');
```

#### Customizing Request Data

Override `_prepareRequestData()` in `Model/Extension.php` to modify billing/shipping data sent to gateway.

### Testing

```bash
# Run Magento unit tests
php bin/magento dev:tests:run unit

# Check code quality
php bin/magento dev:tests:run static

# Test specific module
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/Inovio/Extension/Test/Unit
```

### Debugging

Enable debug mode and logging:
```php
// Check current config value
php bin/magento config:show payment/inovio_extension/debug_log

// Enable debug logging via CLI
php bin/magento config:set payment/inovio_extension/debug_log 1
```

View transaction logs:
```bash
tail -f var/log/system.log | grep -i inovio
```

### Code Standards

- Follow [Magento 2 Coding Standards](https://developer.adobe.com/commerce/php/coding-standards/)
- Use dependency injection (avoid ObjectManager except in specific cases)
- Maintain backward compatibility with Magento 2.3+
- Document all public methods with PHPDoc blocks
- Handle exceptions gracefully with LocalizedException

### Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Make your changes following code standards
4. Test thoroughly in Magento 2.3 and 2.4
5. Commit with clear messages
6. Push to your fork and submit a pull request

## Security Considerations

- **Never log credit card numbers** - The module masks sensitive data in debug logs
- **Use HTTPS only** - SSL required for all production environments
- **Secure credentials** - Store API credentials using Magento's encrypted config values
- **PCI Compliance** - This module does not store credit card data; all processing is done server-to-server
- **Input Validation** - All user input is validated before transmission

## Support

For technical support or merchant account inquiries:
- **Inovio Support**: Contact your Inovio account representative
- **Module Issues**: Open an issue in this repository

## License

Copyright © 2016-2024. All rights reserved.

## Changelog

### Version 2.0.0
- Magento 2.x compatibility
- Modern payment API integration
- Enhanced error handling and logging
- Configurable quantity restrictions
- Multi-store support
- 10 custom API parameter slots
