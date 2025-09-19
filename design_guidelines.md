# Stock Consultant Agent Design Guidelines

## Design Approach
**System-Based Approach**: Material Design with financial industry adaptations
- Prioritizes data clarity and trust-building for financial applications
- Clean, professional aesthetic that builds user confidence
- Clear information hierarchy for complex financial data

## Core Design Elements

### Color Palette
**Primary Colors:**
- Primary Blue: 220 85% 35% (Trust and stability)
- Secondary Green: 140 60% 35% (Growth and positive performance)
- Dark Mode Primary: 220 30% 85%
- Dark Mode Secondary: 140 40% 75%

**Accent Colors:**
- Warning Orange: 35 90% 55% (Risk alerts)
- Error Red: 0 75% 50% (Losses/high risk)
- Success indicators use the secondary green

**Background Colors:**
- Light mode: Clean whites with subtle gray backgrounds (210 15% 98%)
- Dark mode: Deep navy blues (220 25% 8%) with lighter panels (220 20% 12%)

### Typography
- **Primary Font**: Inter (Google Fonts)
- **Data Font**: JetBrains Mono for stock prices and numbers
- **Hierarchy**: h1 (2.5rem), h2 (2rem), h3 (1.5rem), body (1rem), small data (0.875rem)

### Layout System
**Tailwind Spacing Units**: Consistent use of 2, 4, 6, 8, 12, 16
- Component padding: p-4, p-6
- Section spacing: mb-8, mt-12
- Card gaps: gap-6
- Container margins: mx-4, mx-8

### Component Library

**Dashboard Cards:**
- White/dark panels with subtle shadows
- Rounded corners (rounded-lg)
- Clear data sections with dividing lines
- Color-coded performance indicators

**Data Visualization:**
- Clean chart styling with grid lines
- Color-coded sectors (blue, green, purple, orange palette)
- Interactive tooltips with detailed information
- Responsive chart sizing

**Navigation:**
- Clean top navigation with logo and user profile
- Sidebar for dashboard sections (collapsible on mobile)
- Breadcrumb navigation for deep pages
- Active state indicators in primary blue

**Forms & Input:**
- Stock symbol autocomplete with company names
- Quantity inputs with validation
- Clean form styling with floating labels
- Error states in warning orange

**Stock Ticker:**
- Horizontal scrolling ticker at top
- Real-time price updates with color coding
- Minimal, non-distracting design

**Portfolio Components:**
- Holdings table with sortable columns
- Performance cards with percentage changes
- Risk assessment gauges
- Diversification pie charts

### Visual Treatments
**No Hero Images**: This is a utility-focused financial application
**Iconography**: Heroicons for consistency
**Data Emphasis**: Bold typography for important numbers
**Status Indicators**: Color-coded dots and badges for quick scanning
**Gradients**: Minimal use - only for subtle card backgrounds

### Mobile Optimization
- Stacked card layouts on mobile
- Collapsible navigation drawer
- Touch-friendly button sizes (min 44px)
- Horizontal scroll tables for data
- Simplified charts for small screens

### Key UX Principles
- **Trust First**: Clean, professional styling builds confidence
- **Data Clarity**: Clear typography hierarchy for financial information
- **Quick Actions**: Easy portfolio input and report generation
- **Progressive Disclosure**: Show summary first, details on demand
- **Consistent Feedback**: Clear loading states and success confirmations

This design balances professional credibility with modern usability, ensuring users feel confident making financial decisions while maintaining an intuitive, accessible interface.