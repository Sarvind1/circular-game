# Circular Matching Game

A professional drag-and-drop matching game with a circular layout, available in two versions: a lightweight vanilla HTML/CSS/JS version and a modern Next.js + Supabase full-stack application with authentication and database integration.

## 🎮 Features

- **Two Implementations**:
  - **Vanilla Version**: Lightweight HTML/CSS/JS game with CSV/Excel support
  - **Next.js Version**: Full-stack application with Supabase database, authentication, and cloud deployment ready
- **Game Mechanics**:
  - Drag-and-drop matching interface with circular layout
  - Proximity detection with visual feedback (pieces glow when close)
  - Score tracking (time, attempts, streak)
  - Star rating system based on performance
  - Multiple difficulty levels (Easy: 4 pairs, Medium: 5 pairs, Hard: 7 pairs)
- **Custom Content Loading**: Upload CSV or Excel files with custom term-definition pairs
- **Authentication** (Next.js version): Email/password signup and login, or play as guest
- **Database-Driven** (Next.js version): Questions dynamically loaded from Supabase PostgreSQL
- **Responsive Design**: Works on desktop, tablet, and mobile devices

## 📦 Tech Stack

### Vanilla Version
- HTML5, CSS3, JavaScript (ES6+)
- PapaParse 5.4.1 (CSV parsing)
- SheetJS 0.18.5 (Excel parsing)

### Next.js Version
- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS, CSS Modules
- **Backend**: Supabase (PostgreSQL + Auth)
- **Deployment**: Vercel-ready

## 🚀 Quick Start

### Vanilla HTML Version

```bash
# Start a local server
python3 -m http.server 8000
# or
npx serve .

# Open in browser
http://localhost:8000/index.html
```

### Next.js + Supabase Version

1. **Setup environment**:
   ```bash
   cd circular-game-nextjs
   cp .env.example .env.local
   # Edit .env.local with your Supabase credentials
   ```

2. **Create Supabase project**:
   - Go to https://supabase.com and create a new project
   - Get your Project URL and anon key from Settings → API
   - Paste into `.env.local`

3. **Run database migrations**:
   - In Supabase SQL Editor, run both migrations from `supabase/migrations/`
   - See [circular-game-nextjs/SETUP.md](./circular-game-nextjs/SETUP.md) for detailed steps

4. **Install and run**:
   ```bash
   npm install
   npm run dev
   ```

5. **Open**:
   ```
   http://localhost:3000
   ```

## 📁 Project Structure

```
circular-game/
├── index.html                          # Vanilla game (all-in-one file)
├── sample_biology_pack.csv             # Example CSV game pack
├── sample_chemistry_pack.csv            # Example CSV game pack
├── GAME_PACKS_README.md                # CSV/Excel upload documentation
├── circular-game-nextjs/               # Next.js full-stack application
│   ├── app/
│   │   ├── dashboard/                  # Game dashboard (protected route)
│   │   ├── login/                      # Authentication page
│   │   ├── layout.tsx                  # Root layout
│   │   ├── page.tsx                    # Home (redirects to login)
│   │   └── globals.css
│   ├── components/
│   │   ├── CircularGame.tsx            # Main game component
│   │   └── CircularGame.module.css     # Game styles
│   ├── hooks/
│   │   └── useGameData.ts              # Supabase query hook
│   ├── lib/
│   │   └── supabase.ts                 # Supabase client
│   ├── types/
│   │   └── game.ts                     # TypeScript definitions
│   ├── supabase/
│   │   └── migrations/                 # Database schema & seed data
│   ├── package.json
│   ├── tsconfig.json
│   ├── tailwind.config.ts
│   ├── next.config.ts
│   ├── .env.example
│   ├── SETUP.md                        # Detailed setup guide
│   └── README.md
└── README.md                           # This file
```

## 🎯 How to Play

1. **Start the Game**: Click "Start Game" button
2. **Match Pairs**: Drag terms on the left to their corresponding definitions on the right
3. **Proximity Feedback**: Watch for visual feedback (glow effect) when pieces are close together
4. **Complete**: Match all pairs to see your score and star rating
5. **Difficulty Levels**: Switch between Easy, Medium, and Hard before starting
6. **Custom Packs**: Upload CSV/Excel files with your own term-definition pairs

## 📋 Custom Game Packs

### CSV Format

Create a CSV file with `term` and `definition` columns:

```csv
term,definition
Photosynthesis,Process by which plants convert sunlight into energy
Mitochondria,The powerhouse of the cell that produces ATP
DNA,Genetic material that carries hereditary information
```

### Excel Format

Create an Excel file with two columns labeled `Term` and `Definition`.

### Upload

1. Click "Upload CSV/Excel" button
2. Select your file
3. Game automatically loads and shuffles your content

See [GAME_PACKS_README.md](./GAME_PACKS_README.md) for detailed documentation.

## 🛠️ Setup Instructions

### Prerequisites

- Node.js 18+ (for Next.js version)
- Supabase account (for Next.js version): https://supabase.com

### Environment Variables

Copy `.env.example` to `.env.local` and fill in your values:

```bash
cp .env.example .env.local
```

Required variables:
- `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Your Supabase anonymous key

### Running Locally

**Vanilla version**:
```bash
python3 -m http.server 8000
# or
npx serve .
```

**Next.js version**:
```bash
cd circular-game-nextjs
npm install
npm run dev
```

### Deployment

**Vanilla version**: Deploy to any static hosting (GitHub Pages, Vercel, Netlify)

**Next.js version**: Deploy to Vercel with one click:
1. Push code to GitHub
2. Connect repo to Vercel
3. Add Supabase environment variables
4. Deploy

## 📚 Documentation

- [Vanilla Game Packs Documentation](./GAME_PACKS_README.md)
- [Next.js Setup Guide](./circular-game-nextjs/SETUP.md)
- [Next.js README](./circular-game-nextjs/README.md)

## 🧪 Testing

### Database Connection (Next.js)

Verify Supabase integration:
1. Go to Supabase Table Editor → `questions`
2. Edit a term (e.g., "Mitochondria" → "Powerhouse")
3. Refresh the game
4. Confirm the change appears in the game

### Game Functionality

- Drag pieces smoothly across the play area
- Pieces snap together when matched
- Score updates correctly on completion
- Star rating reflects game performance
- Difficulty levels restrict the number of pairs

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

MIT License - See LICENSE file for details

## 📞 Support

For issues, questions, or suggestions, please open a GitHub issue.

---

Built with ❤️ for learning and gameplay
