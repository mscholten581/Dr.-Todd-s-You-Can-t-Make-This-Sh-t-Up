# Dr. Todd’s You Can’t Make This Sh*t Up

Crazy short stories from a career in emergency medicine.

A small web app for dictating short stories one at a time and turning them into a book, with a title page, contents and one chapter per story.

## Using it

1. Open the site and tap **Record a story**.
2. Tap the microphone on your phone keyboard and tell the story. You can also type or paste.
3. Reorder stories with the arrows. Each story becomes a chapter.
4. Open **Read the book** to see it formatted, then save it as an **.epub** e-book (Apple Books, Google Play Books, Kindle via Send to Kindle) or a printable **.html** page.

Leave out patient names, dates and other identifying details.

## Where stories are saved

- **On this website:** stories are saved to one shared book in Supabase. Opening the book takes a shared passcode, entered once per device. The passcode is stored in the Supabase `book_secret` table; change it there to lock everyone out until they enter the new one.
- **In Claude:** the Claude version of this app keeps one shared book for everyone it’s shared with and adds a “Clean up with Claude” button that tidies dictated text.

## Files

- `index.html` is the whole app: one self-contained page with no build step. It loads fonts from Google Fonts, JSZip from cdnjs for the e-book export, and the Supabase client from jsDelivr. The Supabase publishable key in the page is meant to be public; access is controlled by row-level security in the database.

## Keeping the database awake

Free Supabase projects pause after 7 days without activity. The **Supabase keep-alive** workflow (Actions tab) pings the database every 3 days. It writes a heartbeat row when this function exists, and otherwise just reads the `book` table. Run once in Supabase → SQL Editor:

```sql
create table if not exists public.keepalive (id int primary key default 1, pinged_at timestamptz);
alter table public.keepalive enable row level security;
create or replace function public.keep_alive() returns void
language sql security definer set search_path = public as $$
  insert into keepalive (id, pinged_at) values (1, now())
  on conflict (id) do update set pinged_at = now();
$$;
grant execute on function public.keep_alive() to anon;
```

If the workflow fails with curl exit 6, the project has been paused: open the Supabase dashboard, open the project and click **Restore**.
