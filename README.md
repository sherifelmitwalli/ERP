# Egypt Restaurant ERP System

A complete ERP (Enterprise Resource Planning) system designed specifically for restaurants in Egypt, with full compliance to Egyptian Tax Authority (ETA) e-invoicing regulations.

## Features

### Core Modules

1. **Point of Sale (POS)**
   - Fast order taking with category filtering
   - Support for Dine-in, Takeaway, and Delivery
   - Table management
   - Automatic VAT (14%) and service charge (10%) calculation

2. **Order Management**
   - Complete order lifecycle tracking
   - Payment status monitoring
   - ETA e-invoice submission tracking
   - Order history and search

3. **Menu Management**
   - Category and item management
   - Bilingual support (English/Arabic)
   - VAT configuration per item
   - Cost tracking for profitability analysis

4. **Inventory Management**
   - Real-time stock tracking
   - Low stock alerts
   - Stock movement history
   - Reorder point management

5. **Payroll Management**
   - Egypt-compliant payroll calculations
   - Automatic income tax calculation (2024 brackets)
   - Social insurance deductions (11% employee, 18.75% employer)
   - Overtime and bonus management

6. **Reporting & Analytics**
   - Sales reports with date filtering
   - VAT summary for tax filing
   - Category-wise sales analysis
   - Daily/weekly/monthly trends

7. **ETA E-Invoicing Integration**
   - Automatic invoice generation in ETA format
   - JSON/XML invoice export
   - Submission status tracking
   - Compliance validation

## Egypt-Specific Compliance

### VAT (Value Added Tax)
- Standard rate: 14% (as per Egyptian law)
- Automatic calculation on all taxable items
- Separate tracking for VAT reporting

### ETA E-Invoicing
- Full compliance with ETA requirements effective September 15, 2025
- Invoice format follows ETA specifications
- UUID generation for each invoice
- Digital signature ready

### Payroll Compliance
- Income tax brackets (2024):
  - Up to EGP 30,000/year: Exempt
  - EGP 30,001 - 45,000: 10%
  - EGP 45,001 - 60,000: 15%
  - Above EGP 60,000: 20%
- Social Insurance:
  - Employee share: 11% (capped at EGP 2,310)
  - Employer share: 18.75%

## Tech Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS
- **Backend**: Supabase (PostgreSQL + Edge Functions)
- **State Management**: Zustand
- **Data Fetching**: TanStack Query (React Query)
- **Charts**: Recharts
- **Icons**: Lucide React

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd egypt-restaurant-erp
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
```
Edit `.env` with your Supabase credentials.

4. Start the development server:
```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Database Setup

The database schema is managed through Supabase migrations. Run the migrations in the following order:

1. `001_initial_schema.sql` - Core tables
2. `002_row_level_security.sql` - RLS policies
3. `003_basic_functions.sql` - Helper functions
4. `004_payroll_functions.sql` - Payroll calculations
5. `005_eta_functions.sql` - ETA invoice generation

## Project Structure

```
├── src/
│   ├── components/        # Reusable UI components
│   ├── lib/              # Utilities and configurations
│   ├── pages/            # Main application pages
│   ├── stores/           # Zustand state stores
│   ├── App.tsx           # Main app component
│   ├── main.tsx          # Entry point
│   └── index.css         # Global styles
├── supabase/
│   └── functions/        # Edge functions
│       └── eta-invoice/  # ETA integration
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

## Deployment

### Supabase Project
Project ID: `aebfvyzjjypuudpjyykp`
Region: `eu-central-1`

### Environment Variables
Required environment variables:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

## License

MIT License - See LICENSE file for details.

## Support

For support or questions, please contact the development team.

---

**Note**: This system is designed for use in Egypt and follows Egyptian tax regulations. For use in other countries, modifications may be required.
