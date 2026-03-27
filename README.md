# React-tailwind-CSS-setup

npx create-vite@latest my-app --template react
cd my-app
npm install
npm install axios react-router-dom
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p 

/** @type {import('tailwindcss').Config} */
export default {
  content: [
    './src/**/*.{js,ts,jsx,tsx}',
    './components/**/*.{js,ts,jsx,tsx}',
    './index.html',
  ],

  theme: { extend: {}, },
  plugins: [],
}

@tailwind base;
@tailwind components;
@tailwind utilities;
