# Decision Journal - React Native MVP

A mindful decision-making app that helps users avoid impulsive choices by tracking daily feelings on important questions over a set period. Built with React Native, Expo, and Supabase.

## Overview

Decision Journal is designed for affluent, high-achieving individuals who need clarity on critical life decisions. The app uses a Tinder-like swipe interface to collect daily yes/no responses over 7, 14, or 30 days, providing insights and patterns to inform better decision-making.

## Tech Stack

- **React Native** - Cross-platform mobile development
- **Expo** - Development platform and tooling (SDK 54)
- **Expo Router** - File-based routing with tab navigation
- **Supabase** - Backend as a Service (Auth + PostgreSQL + Storage)
- **Tanstack Query** - Server state management and caching
- **React Native Reanimated** - Smooth animations for swipe gestures
- **React Native Gesture Handler** - Touch gesture system
- **TypeScript** - Type safety throughout

## Key Features

- **Swipe Interface**: Tinder-like cards for daily yes/no answers
- **Decision Tracking**: Monitor feelings over 7, 14, or 30-day periods
- **Visual Insights**: Progress tracking, percentages, and completion status
- **History View**: Filter and review all decisions (Active/Completed/All)
- **Results Analysis**: Detailed breakdowns with insights and recommendations
- **Push Notifications**: Daily reminders and inactivity nudges
- **Offline Support**: Optimistic updates with background sync
- **Light/Dark Theme**: Full dual-theme support
- **Background Images**: Optional custom backgrounds for decisions

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- A Supabase account ([supabase.com](https://supabase.com))
- iOS Simulator (Mac) or Android Emulator

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Supabase

#### Create a Supabase Project

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Wait for the project to finish provisioning

#### Run Database Setup

1. Open your Supabase project dashboard
2. Go to the SQL Editor (left sidebar)
3. Create a new query
4. Copy the contents of `supabase-setup.sql` and paste into the SQL editor
5. Click "Run" to execute the setup script

This will create:
- `profiles` table (extends auth.users)
- `decisions` table (stores user decisions)
- `decision_entries` table (stores daily answers)
- Row Level Security (RLS) policies
- Storage bucket for decision images
- Indexes for better performance
- Triggers for automatic profile creation

#### Get API Credentials

1. In your Supabase dashboard, go to Settings → API
2. Copy the following:
   - **Project URL** (e.g., `https://xxxxx.supabase.co`)
   - **Anon/Public Key** (starts with `eyJ...`)

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```bash
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url_here
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here
```

**Important**: Do not commit this file to version control. It's already in `.gitignore`.

### 4. Start the Development Server

```bash
npm start
```

Then:
- Press `i` to open in iOS simulator
- Press `a` to open in Android emulator
- Scan the QR code with Expo Go on your physical device

## Project Structure

```
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx          # Tab navigator (Decide/History)
│   │   ├── index.tsx            # Decide tab (swipe interface)
│   │   └── history.tsx          # History tab (decision list)
│   ├── decision-result/
│   │   └── [id].tsx            # Individual decision results
│   ├── create-decision.tsx      # Create new decision modal
│   ├── _layout.tsx             # Root layout with providers
│   └── +not-found.tsx          # 404 screen
├── components/
│   ├── SwipeCard.tsx           # Tinder-like swipe card
│   ├── DecisionHistory.tsx     # Decision list with filtering
│   ├── ThemeToggle.tsx         # Light/dark mode toggle
│   └── OfflineIndicator.tsx    # Network status indicator
├── lib/
│   ├── types.ts                # TypeScript type definitions
│   ├── supabase.ts             # Supabase client config
│   ├── query-client.ts         # Tanstack Query setup
│   └── notifications.ts        # Push notification utilities
├── constants/
│   └── theme.ts                # Color palette and theme config
├── supabase-setup.sql          # Database setup script
├── .env                        # Environment variables (not in git)
└── README.md                   # This file
```

## Available Scripts

- `npm start` - Start the Expo development server
- `npm run android` - Start on Android emulator
- `npm run ios` - Start on iOS simulator
- `npm run web` - Start on web browser
- `npm run lint` - Run ESLint

## Database Schema

### profiles
```sql
- id: UUID (primary key, references auth.users)
- email: TEXT
- created_at: TIMESTAMP
```

### decisions
```sql
- id: UUID (primary key)
- user_id: UUID (foreign key)
- question: TEXT
- timeframe: INTEGER (7, 14, or 30)
- status: TEXT ('active' or 'completed')
- background_image_url: TEXT (optional)
- created_at: TIMESTAMP
- completed_at: TIMESTAMP (nullable)
```

### decision_entries
```sql
- id: UUID (primary key)
- decision_id: UUID (foreign key)
- user_id: UUID (foreign key)
- answer: BOOLEAN (true = yes, false = no)
- entry_date: DATE
- created_at: TIMESTAMP
- UNIQUE constraint on (decision_id, entry_date)
```

## User Flow

1. **First Launch**: User sees empty state, prompted to create first decision
2. **Create Decision**: User enters question, selects timeframe (7/14/30 days), optionally adds background image
3. **Daily Swipe**: User swipes right for "Yes", left for "No" on each active decision
4. **Track Progress**: View progress bars, day counters, and remaining days
5. **View History**: Filter decisions by Active/Completed/All
6. **See Results**: Detailed breakdown with percentages, charts, and insights
7. **Complete Decision**: When timeframe ends, decision marked complete with final summary

## Key Components

### SwipeCard
- Tinder-style swipe gestures with rotation and fade
- Visual feedback (green border for Yes, red for No)
- Haptic feedback on swipe and threshold
- Progress indicator and day counter
- Background image support

### DecisionHistory
- Filterable list (All/Active/Completed)
- Card-based layout with stats
- Shows Yes/No counts and progress
- Tappable cards navigate to detailed results

### Create Decision
- Text input with character counter (200 max)
- Timeframe selector (7/14/30 days)
- Optional image picker for backgrounds
- Image upload to Supabase Storage
- Form validation

### Decision Results
- Summary stats (Yes%, No%, completion)
- Visual progress indicators
- Answer history timeline
- Contextual insights based on response patterns

## Notification System

### Daily Reminders
- Default: 9:00 AM daily
- Reminds user to answer today's questions
- Customizable time in `lib/notifications.ts`

### Inactivity Reminders
- Triggers after 3 days of no activity
- Encourages user to return to app
- Automatically resets on user activity

### Setup
Notifications are automatically initialized in `app/_layout.tsx`. No additional configuration needed for development.

For production:
1. Configure push notification credentials in Expo
2. Test on physical devices (not simulators)
3. Request proper permissions in app.json

## Offline Support

The app uses Tanstack Query's optimistic updates for offline support:

- **Swipe actions** are cached locally
- **Automatic sync** when connection restored
- **Network status indicator** at top of screen
- **Retry logic** for failed operations

## Theme System

The app uses a calming color palette designed for mindful decision-making:

### Light Mode
- Background: `#F8FAFC`
- Primary: `#6366F1` (Indigo)
- Success: `#10B981` (Emerald)
- Warning: `#F59E0B` (Amber)
- Error: `#EF4444` (Red)

### Dark Mode
- Background: `#0F172A`
- Primary: `#818CF8` (Light Indigo)
- Success: `#34D399` (Light Emerald)
- Warning: `#FBBF24` (Light Amber)
- Error: `#F87171` (Light Red)

Theme automatically follows system preferences via `expo-system-ui`.

## Authentication Setup

Currently, the app is configured to work without authentication for MVP testing. To add authentication:

1. Enable Email/Password auth in Supabase dashboard
2. Create auth screens (sign-in, sign-up)
3. Add auth context provider
4. Protect routes with auth guards
5. Update RLS policies as needed

See Supabase docs for detailed auth setup: [supabase.com/docs/guides/auth](https://supabase.com/docs/guides/auth)

## Storage Setup

Background images are stored in Supabase Storage:

1. Bucket: `decision-images`
2. Public access enabled for viewing
3. RLS policies restrict uploads to authenticated users
4. Images organized by user ID folders

The setup script (`supabase-setup.sql`) creates this automatically.

## Troubleshooting

### "Cannot connect to Supabase"
- Check that `.env` file exists with correct credentials
- Verify Supabase project is running (not paused)
- Check network connection

### "Storage bucket not found"
- Run the storage policies section of `supabase-setup.sql`
- Or manually create `decision-images` bucket in Supabase dashboard

### Swipe gestures not working
- Make sure you're running on a physical device or properly configured simulator
- Check that `react-native-gesture-handler` is properly installed
- Try restarting the dev server

### Notifications not appearing
- Notifications only work on physical devices
- Check that permissions were granted
- iOS: Ensure proper signing and provisioning
- Android: Check notification channel settings

## Performance Optimization

- **Query caching**: 5-minute stale time for queries
- **Optimistic updates**: Instant UI feedback
- **Image optimization**: 0.8 quality JPEG compression
- **Lazy loading**: Images loaded on demand
- **Index optimization**: Database indexes on key columns

## Future Enhancements

Potential features for future versions:
- User authentication and profiles
- Social features (share decisions)
- Advanced analytics and trends
- Export data (PDF/CSV)
- Reminders per decision
- Custom notification times
- Tags and categories
- Multi-language support
- Voice input for questions
- Integration with calendar apps

## Learn More

- [Expo Documentation](https://docs.expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [Supabase Documentation](https://supabase.com/docs)
- [Tanstack Query](https://tanstack.com/query/latest)
- [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/)

## Support

For issues or questions:
1. Check existing documentation
2. Review Supabase and Expo docs
3. Check GitHub issues (if applicable)

## License

MIT License - Feel free to use this code for your projects.

---

Built with love for better decision-making.
# trustbutverify-rn
