# Resume Builder & Parser

A modern, full-featured resume builder and parser application built with Next.js, React, and TypeScript. Create professional resumes from scratch or import existing PDF resumes and edit them with an intuitive interface.

## 🌐 Live Demo

**Try the application:** [https://resume-builder-9zvh.vercel.app/resume-builder](https://resume-builder-9zvh.vercel.app/resume-builder)

![Resume Builder Interface](screenshot.png)

## 🚀 Features

### Resume Builder
- **Interactive Form Interface**: Easy-to-use forms for all resume sections
- **Real-time Preview**: Live preview of your resume as you type
- **Multiple Themes**: Various professional resume templates
- **PDF Export**: Download your resume as a high-quality PDF
- **Responsive Design**: Works seamlessly on desktop and mobile devices

### Resume Parser
- **PDF Import**: Upload existing PDF resumes to extract and edit content
- **Smart Parsing**: Advanced algorithm to parse resume sections automatically
- **ATS Optimization**: Test how well your resume performs with ATS systems
- **Playground Mode**: Interactive demo with sample resumes

### Resume Sections
- **Profile**: Name, contact information, summary, and location
- **Work Experience**: Company, job title, dates, and descriptions
- **Education**: School, degree, dates, GPA, and descriptions
- **Projects**: Project name, dates, and detailed descriptions
- **Skills**: Featured skills with ratings and additional descriptions
- **Custom Sections**: Add any additional sections as needed

## 🛠️ Tech Stack

- **Framework**: Next.js 14.1.0
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit
- **PDF Generation**: @react-pdf/renderer
- **PDF Parsing**: pdfjs-dist
- **UI Components**: Custom components with Framer Motion animations
- **Fonts**: Multiple professional font options (Lato, Roboto, Montserrat, etc.)

## 📁 Project Structure

```
app/
├── components/                 # Reusable UI components
│   ├── Resume/               # Resume display components
│   │   ├── ResumePDF/        # PDF generation components
│   │   └── ResumeControlBar.tsx
│   ├── ResumeForm/           # Form components for resume sections
│   │   ├── ProfileForm.tsx
│   │   ├── WorkExperiencesForm.tsx
│   │   ├── EducationsForm.tsx
│   │   ├── ProjectsForm.tsx
│   │   ├── SkillsForm.tsx
│   │   └── ThemeForm/        # Theme selection components
│   ├── ResumeDropzone.tsx    # PDF upload component
│   └── fonts/                # Font management
├── home/                     # Landing page components
│   ├── Hero.tsx
│   ├── Steps.tsx
│   └── AutoTypingResume.tsx
├── lib/                      # Utility libraries
│   ├── redux/                # State management
│   └── parse-resume-from-pdf/ # PDF parsing logic
├── resume-builder/           # Main resume builder page
├── resume-import/            # Resume import page
└── resume-parser/            # Resume parser playground
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm, yarn, pnpm, or bun

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd resume-builder-master
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 📖 Usage

### Creating a Resume from Scratch

1. Navigate to the homepage
2. Click "Create Resume" 
3. Fill out the profile information
4. Add work experience, education, projects, and skills
5. Customize the theme and layout
6. Preview your resume in real-time
7. Download as PDF when ready

### Importing an Existing Resume

1. Go to the "Import Resume" page
2. Upload your PDF resume
3. The system will automatically parse the content
4. Review and edit the extracted information
5. Customize the design and layout
6. Download your updated resume

### Resume Parser Playground

1. Visit the "Resume Parser" page
2. Try the sample resumes to see parsing results
3. Upload your own resume to test ATS compatibility
4. Analyze how well your resume content is structured

## 🎨 Customization

### Themes
The application includes multiple professional themes with different:
- Font families (Lato, Roboto, Montserrat, etc.)
- Color schemes
- Layout styles
- Typography options

### Fonts
- **Serif**: Lora, Merriweather, Playfair Display
- **Sans-serif**: Lato, Montserrat, Open Sans, Raleway, Roboto
- **Monospace**: Roboto Slab

## 🔧 Configuration

### Next.js Configuration
The application is configured for:
- Standalone output for deployment
- Canvas and encoding aliases disabled for PDF generation
- ESLint and TypeScript errors ignored during builds

### Redux Store
State management includes:
- Resume data (profile, work experience, education, etc.)
- Settings (theme, fonts, layout preferences)
- Local storage persistence

## 📦 Build & Deployment

### Build for Production
```bash
npm run build
```

### Start Production Server
```bash
npm start
```

### Deploy
The application is configured for easy deployment on Vercel or any platform that supports Next.js.

## 🧪 Development

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

### Key Dependencies
- **@react-pdf/renderer**: PDF generation
- **@reduxjs/toolkit**: State management
- **framer-motion**: Animations
- **pdfjs-dist**: PDF parsing
- **tailwindcss**: Styling

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is private and proprietary.

## 🆘 Support

For support and questions, please refer to the documentation or create an issue in the repository.

---

**Built with ❤️ using Next.js, React, and TypeScript**