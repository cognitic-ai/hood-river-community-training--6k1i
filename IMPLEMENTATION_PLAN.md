# Hood River Community Training App - Implementation Plan

## Overview
Building a mobile-first community workout coordination app where organizers can post workouts (runs, rucks, hikes, track days) and users can sign up, log results, and see each other's scores.

## Technical Architecture

### Backend Choice: Supabase
- **Authentication**: Built-in auth with multiple providers
- **Database**: PostgreSQL with real-time subscriptions
- **Storage**: For future photo uploads
- **Push Notifications**: Via Supabase Edge Functions + Expo Push Notification Service
- **APIs**: Auto-generated REST and real-time APIs

### Frontend: Expo with React Native
- **Navigation**: Expo Router with file-based routing
- **UI**: Native iOS components with SF Symbols, adaptive theming
- **State**: React hooks + Supabase real-time subscriptions
- **Maps**: react-native-maps (native) + leaflet (web)

## Database Schema

### Tables

#### users
```sql
- id (uuid, primary key)
- email (text)
- full_name (text)
- avatar_url (text, nullable)
- role (enum: 'admin', 'member') - default 'member'
- expo_push_token (text, nullable)
- created_at (timestamp)
```

#### workouts
```sql
- id (uuid, primary key)
- created_by (uuid, foreign key -> users.id)
- title (text) - e.g., "Saturday Morning Run"
- type (enum: 'run', 'ruck', 'hike', 'track')
- description (text, nullable)
- location_name (text) - e.g., "Hood River Waterfront Park"
- location_lat (decimal, nullable)
- location_lng (decimal, nullable)
- scheduled_at (timestamp)
- notes (text, nullable) - Additional info for participants
- created_at (timestamp)
- updated_at (timestamp)
```

#### workout_signups
```sql
- id (uuid, primary key)
- workout_id (uuid, foreign key -> workouts.id)
- user_id (uuid, foreign key -> users.id)
- created_at (timestamp)
- unique constraint on (workout_id, user_id)
```

#### workout_results
```sql
- id (uuid, primary key)
- workout_id (uuid, foreign key -> workouts.id)
- user_id (uuid, foreign key -> users.id)
- time_minutes (decimal, nullable) - e.g., 45.5 for 45 min 30 sec
- distance_miles (decimal, nullable) - e.g., 5.2 miles
- notes (text, nullable)
- created_at (timestamp)
- updated_at (timestamp)
- unique constraint on (workout_id, user_id)
```

### Row Level Security (RLS) Policies
- **users**: Users can read all, update only their own
- **workouts**: All can read, only admins can create/update/delete
- **workout_signups**: All can read, users can create/delete their own
- **workout_results**: All can read, users can create/update their own

## App Structure

### Navigation Tabs
```
/(home) - Workouts Feed
/(profile) - User Profile & Settings
```

### Route Structure
```
src/
├── app/
│   ├── _layout.tsx                    # Root layout with tabs
│   ├── (home)/
│   │   ├── _layout.tsx                # Stack for home flow
│   │   ├── index.tsx                  # Workouts feed
│   │   └── workout/[id].tsx           # Workout detail
│   ├── (profile)/
│   │   ├── _layout.tsx                # Stack for profile flow
│   │   ├── index.tsx                  # Profile view
│   │   └── create-workout.tsx         # Create workout (admin only)
│   └── auth/
│       ├── sign-in.tsx                # Sign in screen
│       └── sign-up.tsx                # Sign up screen
├── components/
│   ├── theme-provider.tsx             # Existing theme provider
│   ├── workout-card.tsx               # Workout list item
│   ├── workout-detail-header.tsx      # Workout header with location
│   ├── signup-list.tsx                # List of signed up users
│   ├── result-card.tsx                # Individual result display
│   ├── results-list.tsx               # All results for a workout
│   └── map-view.tsx (.native/.web)    # Platform-specific maps
├── lib/
│   ├── supabase.ts                    # Supabase client setup
│   ├── auth.tsx                       # Auth context provider
│   └── types.ts                       # TypeScript types
└── hooks/
    ├── use-workouts.ts                # Fetch workouts with real-time
    ├── use-workout-detail.ts          # Single workout + signups + results
    └── use-auth.ts                    # Auth state hook
```

## Implementation Phases

### Phase 1: Project Setup & Authentication (Core Foundation)
**Files to create/modify:**
- Install dependencies: supabase-js, @supabase/auth-helpers-react, react-native-maps, react-native-safe-area-context
- Create `lib/supabase.ts` - Supabase client configuration
- Create `lib/types.ts` - TypeScript interfaces
- Create `lib/auth.tsx` - Auth context provider
- Create `app/auth/sign-in.tsx` - Sign in screen
- Create `app/auth/sign-up.tsx` - Sign up screen
- Modify `app/_layout.tsx` - Add auth check and redirect

**Database setup:**
- Create users table with RLS policies
- Set up auth trigger to create user record on signup

### Phase 2: Workouts Feed & Detail View
**Files to create:**
- Create `app/(home)/_layout.tsx` - Stack navigator for home
- Modify `app/(home)/index.tsx` - Workouts feed (list view)
- Create `app/(home)/workout/[id].tsx` - Workout detail screen
- Create `components/workout-card.tsx` - Workout card component
- Create `components/workout-detail-header.tsx` - Detail header
- Create `components/map-view.native.tsx` - Native map component
- Create `components/map-view.web.tsx` - Web map component
- Create `hooks/use-workouts.ts` - Hook for fetching workouts
- Create `hooks/use-workout-detail.ts` - Hook for single workout

**Database setup:**
- Create workouts table with RLS policies

### Phase 3: Signup Functionality
**Files to create/modify:**
- Modify `app/(home)/workout/[id].tsx` - Add signup button and list
- Create `components/signup-list.tsx` - Display signed up users
- Extend `hooks/use-workout-detail.ts` - Include signups

**Database setup:**
- Create workout_signups table with RLS policies

### Phase 4: Results Logging & Leaderboard
**Files to create/modify:**
- Modify `app/(home)/workout/[id].tsx` - Add results section
- Create `components/result-card.tsx` - Individual result display
- Create `components/results-list.tsx` - All results sorted by time
- Create `app/(home)/workout/[id]/log-result.tsx` - Result logging modal/sheet
- Extend `hooks/use-workout-detail.ts` - Include results

**Database setup:**
- Create workout_results table with RLS policies

### Phase 5: Admin Workout Creation
**Files to create:**
- Create `app/(profile)/_layout.tsx` - Stack navigator for profile
- Create `app/(profile)/index.tsx` - Profile screen with admin options
- Create `app/(profile)/create-workout.tsx` - Workout creation form
- Add location picker with map integration

### Phase 6: Messaging & Notifications
**Files to create/modify:**
- Set up Expo Push Notification service
- Create Supabase Edge Function for sending notifications
- Add push token registration in auth flow
- Implement notification triggers:
  - New workout posted
  - Reminder before workout (1 day, 1 hour)
  - User signs up for your workout (for admins)
- Create `app/(profile)/notifications.tsx` - Notification settings

**Database additions:**
- Add expo_push_token to users table

### Phase 7: Polish & UX Enhancements
- Add loading states and error handling
- Add pull-to-refresh on feeds
- Add optimistic updates for signups
- Add workout type filters
- Add calendar integration (add to calendar button)
- Add dark mode polish with @bacons/apple-colors
- Add haptic feedback on interactions

## Key Features by Screen

### Workouts Feed (`/(home)/index.tsx`)
- List of upcoming workouts
- Filter by type (run, ruck, hike, track)
- Pull to refresh
- Tap to view details

### Workout Detail (`/(home)/workout/[id].tsx`)
- Workout info (title, type, time, location)
- Map showing location
- Description and notes
- Sign up button (toggle on/off)
- List of signed up users
- Results section (after workout time)
  - Log your result button
  - Leaderboard sorted by time/distance
- Admin: Send message button

### Create Workout (`/(profile)/create-workout.tsx`) - Admin Only
- Title input
- Type selector (run, ruck, hike, track)
- Date/time picker
- Location picker (search + map)
- Description textarea
- Notes textarea
- Create button

### Profile (`/(profile)/index.tsx`)
- User info (name, email, avatar)
- My upcoming workouts
- My past results
- Admin section (if admin):
  - Create workout button
  - Manage users button (future)
- Notification settings
- Sign out

## Dependencies to Install

```bash
bunx expo add @supabase/supabase-js
bunx expo add react-native-maps
bunx expo add expo-location
bunx expo add @react-native-community/datetimepicker
bunx expo add expo-notifications
bunx expo add @bacons/apple-colors
bunx expo add leaflet  # for web maps
```

## Environment Variables (.env)
```
EXPO_PUBLIC_SUPABASE_URL=your-supabase-url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

## Supabase Setup Steps
1. Create new Supabase project
2. Run SQL migrations to create tables
3. Enable RLS on all tables
4. Configure auth providers (email/password minimum)
5. Create Edge Function for push notifications
6. Get project URL and anon key

## Success Criteria
- ✅ Users can sign up and sign in
- ✅ Users can view list of workouts
- ✅ Users can view workout details with map
- ✅ Users can sign up for workouts
- ✅ Users can see who else is signed up
- ✅ Users can log their results after workout
- ✅ Users can see leaderboard of results
- ✅ Admins can create new workouts with location
- ✅ Admins can send messages/notifications to all users
- ✅ Real-time updates when users sign up or post results

## Future Enhancements (Post-MVP)
- Photo uploads with results
- Comments on workouts
- User profiles with stats (total workouts, total distance, streaks)
- Calendar view of workouts
- Workout series/recurring workouts
- In-app messaging
- Community feed
- Email notifications via Resend
