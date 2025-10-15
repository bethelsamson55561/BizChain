# BizChain - On-Chain Business Licensing Registry 🗂️

## Overview

BizChain is a comprehensive on-chain business licensing registry built on Stacks using Clarity smart contracts. This system enables governments, regulatory bodies, and businesses to manage, verify, and track business licenses in a transparent, immutable, and decentralized manner.

## 🎯 Core Features

### Business Registration & Management
- **Business Registration**: Register new businesses with comprehensive details
- **License Management**: Issue, renew, and revoke business licenses
- **Owner Management**: Transfer business ownership securely
- **Status Tracking**: Monitor active, suspended, or revoked license statuses

### License Verification
- **Real-time Verification**: Instantly verify business license authenticity
- **Public Registry**: Transparent access to verified business information
- **Compliance Tracking**: Monitor regulatory compliance and violations
- **Audit Trail**: Complete history of all license-related transactions

## 🏗️ System Architecture

The BizChain system consists of two main smart contracts:

1. **business-registry.clar** - Core business and license management
2. **license-verifier.clar** - License verification and compliance tracking

## 📋 Contract Details

### Business Registry Contract

**Key Data Structures:**
- Business profiles with detailed information
- License records with expiration tracking
- Owner management and transfer capabilities
- Fee structure and payment handling

**Main Functions:**
- `register-business`: Register a new business
- `issue-license`: Issue a license to a registered business
- `renew-license`: Renew an existing license
- `revoke-license`: Revoke a business license
- `transfer-ownership`: Transfer business to new owner
- `update-business-info`: Update business details
- `get-business-info`: Retrieve business information
- `check-license-status`: Check current license status

### License Verifier Contract

**Key Features:**
- License authenticity verification
- Compliance status checking
- Violation tracking and reporting
- Public verification endpoints

**Main Functions:**
- `verify-license`: Verify license authenticity
- `check-compliance`: Check business compliance status
- `report-violation`: Report compliance violations
- `get-verification-history`: Get verification audit trail
- `is-license-valid`: Simple license validity check

## 🚀 Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for transactions
- Node.js and npm (for testing)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd BizChain
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

## 💼 Usage Examples

### Registering a New Business

```clarity
(contract-call? .business-registry register-business 
    u1 ;; business-type (1 = Corporation)
    "Tech Innovations LLC" ;; name
    "Advanced software development services" ;; description
    "tech@innovations.com" ;; contact
    "123 Tech Street, Silicon Valley" ;; address
)
```

### Issuing a License

```clarity
(contract-call? .business-registry issue-license 
    u123 ;; business-id
    u1 ;; license-type (1 = General Business)
    u52560000 ;; duration (1 year in blocks)
)
```

### Verifying a License

```clarity
(contract-call? .license-verifier verify-license 
    u123 ;; business-id
)
```

## 🔐 Security Features

- **Multi-signature Support**: Critical operations require multiple approvals
- **Role-based Access**: Different permission levels for regulators and businesses
- **Immutable Records**: All transactions permanently recorded on blockchain
- **Fraud Prevention**: Built-in mechanisms to prevent license fraud

## 📊 Business Types

The system supports various business types:
- `u1` - Corporation
- `u2` - LLC (Limited Liability Company)  
- `u3` - Partnership
- `u4` - Sole Proprietorship
- `u5` - Non-Profit Organization

## 📜 License Types

Different license categories:
- `u1` - General Business License
- `u2` - Professional Services License
- `u3` - Retail License
- `u4` - Manufacturing License
- `u5` - Food Service License
- `u6` - Construction License

## 🎛️ Admin Functions

Regulatory authorities have access to additional functions:
- License revocation and suspension
- Fee structure management
- Compliance monitoring and reporting
- System configuration updates

## 🧪 Testing

The project includes comprehensive tests covering:
- Business registration workflows
- License issuance and renewal
- Ownership transfers
- Verification processes
- Edge cases and error handling

Run tests with:
```bash
clarinet test
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue on GitHub
- Contact the development team
- Check the documentation wiki

## 🔮 Future Enhancements

- Cross-chain compatibility
- Integration with government databases
- Mobile application for license verification
- Automated compliance monitoring
- Analytics dashboard for regulators

---

**Built with ❤️ using Clarity and Stacks blockchain technology**