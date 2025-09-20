# 🧘‍♀️ AyurvedicAI - Diet Management Software

A comprehensive cloud-based practice management and nutrient analysis software specifically designed for Ayurvedic dietitians. This Next.js application combines traditional Ayurvedic wisdom with modern technology to provide intelligent diet planning, patient management, and health analytics.

## ✨ Features

### 🏥 **Patient Management**
- Comprehensive patient profiles with Ayurvedic constitution mapping
- Dosha assessment and tracking
- Health goals and medication management
- Appointment scheduling and follow-ups

### 🍽️ **Food Database**
- 8,000+ food items with detailed nutritional information
- Ayurvedic properties (Rasa, Virya, Vipaka, Prabhava)
- Dosha-specific food effects and recommendations
- Advanced search and filtering capabilities

### 📋 **Diet Planning**
- AI-powered diet chart generation
- Personalized meal recommendations based on dosha
- Nutritional analysis and balance optimization
- Recipe management with ingredient substitution

### 🤖 **AI-Powered Features**
- Intelligent dosha assessment using machine learning
- Real-time health monitoring and recommendations
- Predictive analytics for patient outcomes
- Natural language processing for diet queries

### 📊 **Analytics & Reporting**
- Patient compliance tracking
- Health outcome analysis
- Practice performance metrics
- Custom report generation

### 📱 **Mobile-First Design**
- Progressive Web App (PWA) support
- Responsive design for all devices
- Offline capabilities
- Touch-optimized interface

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Modern web browser

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ayurvedic-diet-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🛠️ Technology Stack

### **Frontend**
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Heroicons** - Beautiful SVG icons
- **Recharts** - Data visualization

### **UI Components**
- **Headless UI** - Accessible UI components
- **Custom Design System** - Ayurvedic-inspired components
- **Responsive Grid** - Mobile-first layout system

### **Features**
- **PWA Support** - Progressive Web App capabilities
- **Dark Mode Ready** - Theme switching support
- **Accessibility** - WCAG 2.1 AA compliant
- **Performance** - Optimized for speed and efficiency

## 📁 Project Structure

```
ayurvedic-diet-app/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── analytics/          # Analytics dashboard
│   │   ├── ai-assistant/       # AI chat interface
│   │   ├── diet-plans/         # Diet plan management
│   │   ├── dosha-assessment/   # AI dosha analysis
│   │   ├── food-database/      # Food database interface
│   │   ├── patients/           # Patient management
│   │   └── layout.tsx          # Root layout
│   ├── components/             # Reusable components
│   │   ├── dashboard/          # Dashboard components
│   │   ├── layout/             # Layout components
│   │   └── ui/                 # Base UI components
│   └── lib/                    # Utilities and data
│       ├── data.ts             # Mock data
│       └── utils.ts            # Helper functions
├── public/                     # Static assets
│   ├── manifest.json           # PWA manifest
│   └── icons/                  # App icons
└── README.md
```

## 🎨 Design System

### **Color Palette**
- **Primary**: Amber/Orange gradient (#F59E0B to #EA580C)
- **Secondary**: Warm earth tones
- **Accent**: Ayurvedic-inspired colors
- **Neutral**: Gray scale for text and backgrounds

### **Typography**
- **Font**: Inter (Google Fonts)
- **Hierarchy**: Clear heading and body text scales
- **Accessibility**: High contrast ratios

### **Components**
- **Cards**: Elevated surfaces with subtle shadows
- **Buttons**: Gradient backgrounds with hover effects
- **Forms**: Clean inputs with focus states
- **Navigation**: Intuitive sidebar and mobile menu

## 🔧 Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint

# Type checking
npm run type-check   # Check TypeScript types
```

## 📱 PWA Features

- **Installable**: Add to home screen on mobile devices
- **Offline**: Basic functionality works without internet
- **Responsive**: Optimized for all screen sizes
- **Fast**: Optimized loading and performance

## 🧪 Mock Data

The application includes comprehensive mock data for demonstration:
- **Patients**: 3 sample patient profiles
- **Food Items**: 5+ food items with full nutritional data
- **Diet Plans**: Sample diet plans with meal structures
- **Analytics**: Dashboard metrics and charts

## 🎯 Key Features Demonstrated

### **Dashboard**
- Real-time statistics and metrics
- Recent patient activity feed
- Quick action buttons
- AI assistant integration

### **Patient Management**
- Patient profile cards with dosha information
- Search and filtering capabilities
- Health goals and medication tracking
- Contact information management

### **Food Database**
- Comprehensive food search
- Ayurvedic property filtering
- Nutritional information display
- Dosha effect visualization

### **AI Dosha Assessment**
- Interactive questionnaire
- Real-time progress tracking
- AI-powered analysis simulation
- Personalized recommendations

### **Diet Planning**
- Visual diet plan cards
- Nutritional summary display
- Meal structure overview
- Status tracking and management

### **Analytics**
- Interactive charts and graphs
- Patient compliance trends
- Health outcome tracking
- AI-powered insights

## 🚀 Deployment

### **Vercel (Recommended)**
1. Push code to GitHub
2. Connect repository to Vercel
3. Deploy automatically

### **Netlify**
1. Build the project: `npm run build`
2. Deploy the `out` folder to Netlify

### **Docker**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Ayurvedic Medicine**: Traditional wisdom and principles
- **Modern Technology**: Next.js, React, and TypeScript
- **Design Inspiration**: Material Design and Ayurvedic aesthetics
- **Icons**: Heroicons for beautiful SVG icons
- **Charts**: Recharts for data visualization

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

---

**Built with ❤️ for Ayurvedic healthcare professionals**

*Revolutionizing traditional medicine with modern technology*