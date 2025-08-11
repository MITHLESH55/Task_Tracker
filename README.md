# ✓ Task Tracker

A modern, responsive task management application built with React and Supabase. Features a beautiful glassmorphism design with smooth animations and real-time data synchronization.

![Task Tracker Preview](public/Images/Preview.png)

## 🌟 Features

### ✨ **Core Functionality**
- ✅ Add new tasks with intuitive input
- ✅ Mark tasks as complete/incomplete
- ✅ Delete tasks with confirmation
- ✅ Real-time data persistence with Supabase
- ✅ Task completion statistics

### 🎨 **Modern UI/UX**
- 🌈 Beautiful glassmorphism design
- 🎭 Smooth animations and transitions
- 📱 Fully responsive for all devices
- 🔄 Loading states and micro-interactions
- 📊 Visual task completion progress
- 🎯 Organized pending/completed sections

### 🚀 **Technical Highlights**
- ⚡ Built with React Hooks (useState, useEffect)
- 🗄️ Supabase backend integration
- 💅 Custom CSS with modern design patterns
- 🎨 No external UI libraries - pure CSS artistry
- 📦 Optimized component structure

## 🛠️ Tech Stack

- **Frontend:** React 18
- **Backend:** Supabase
- **Styling:** Custom CSS with glassmorphism effects
- **State Management:** React Hooks
- **Build Tool:** Create React App

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Supabase account and project

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/task-tracker.git
cd task-tracker
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Set up Supabase

1. Create a new project at [supabase.com](https://supabase.com)
2. Go to Settings > API to get your project URL and anon key
3. Create a `supabaseClient.js` file in your `src` folder:

```javascript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = 'YOUR_SUPABASE_URL'
const supabaseAnonKey = 'YOUR_SUPABASE_ANON_KEY'

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

### 4. Database Setup

Create a `tasks` table in your Supabase database:

```sql
CREATE TABLE tasks (
  id SERIAL PRIMARY KEY,
  description TEXT NOT NULL,
  completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security (optional but recommended)
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;

-- Create a policy to allow all operations (adjust as needed)
CREATE POLICY "Allow all operations on tasks" ON tasks
FOR ALL USING (true);
```

### 5. Start the Development Server
```bash
npm start
# or
yarn start
```

Open [http://localhost:3000](http://localhost:3000) to view the app in your browser.

## 📁 Project Structure

```
src/
├── components/
│   ├── TaskForm.js          # Task input component
│   ├── TaskForm.css         # Form styling
│   ├── TaskList.js          # Task display component
│   └── TaskList.css         # List styling
├── App.js                   # Main application component
├── App.css                  # Main application styles
├── supabaseClient.js        # Supabase configuration
└── index.js                 # React app entry point
```

## 🎨 Design System

### Color Palette
- **Primary Gradient:** `#667eea` to `#764ba2`
- **Success:** `#4CAF50` to `#45a049`
- **Danger:** `#e74c3c`
- **Background:** Glassmorphism with backdrop blur
- **Text:** `#2c3e50` (dark) / `#7f8c8d` (muted)

### Key Design Elements
- **Glassmorphism:** `backdrop-filter: blur(10px)`
- **Border Radius:** 16px for cards, 12px for inputs
- **Shadows:** Subtle with `rgba(0, 0, 0, 0.1)`
- **Animations:** 0.3s ease transitions

## 🚀 Available Scripts

### Development
```bash
npm start          # Start development server
npm test           # Run test suite
npm run build      # Build for production
```

### Production Build
```bash
npm run build
```
Creates an optimized production build in the `build` folder.

## 🌐 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables for Supabase
4. Deploy automatically

### Netlify
1. Build the project: `npm run build`
2. Drag and drop the `build` folder to Netlify
3. Configure environment variables

### Other Platforms
The build folder can be deployed to any static hosting service.

## 🔧 Configuration

### Environment Variables
Create a `.env.local` file for local development:

```env
REACT_APP_SUPABASE_URL=your_supabase_url_here
REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key_here
```

## 🎯 Usage

### Adding Tasks
1. Type your task in the input field
2. Click the "+" button or press Enter
3. Task appears in the "Pending" section

### Managing Tasks
- **Complete:** Click on the task text or checkbox
- **Delete:** Click the trash icon
- **View Stats:** Check the completion counter in the header

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [React](https://reactjs.org/) - The web framework used
- [Supabase](https://supabase.com/) - Backend as a service
- [Create React App](https://github.com/facebook/create-react-app) - Project bootstrap
- Modern CSS techniques and glassmorphism design inspiration

## 📞 Support

If you have any questions or run into issues:

1. Check the [Issues](https://github.com/yourusername/task-tracker/issues) page
2. Create a new issue with detailed information
3. Contact: your.email@example.com

---

**Made with ❤️ and modern web technologies**