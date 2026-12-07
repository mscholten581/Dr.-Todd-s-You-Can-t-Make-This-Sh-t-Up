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

- **On this website:** stories are saved to one shared book in Firebase (Cloud Firestore, free Spark plan, which doesn't pause). Opening the book takes a shared passcode, entered once per device. The passcode itself is never stored: the book lives at a path made from a SHA-256 hash of it, and the database rules block listing books, so only someone with the passcode can find it.
- **In Claude:** the Claude version of this app keeps one shared book for everyone it’s shared with and adds a “Clean up with Claude” button that tidies dictated text.

## Files

- `index.html` is the whole app: one self-contained page with no build step. It loads fonts from Google Fonts, JSZip from cdnjs for the e-book export, and the Firebase SDK from jsDelivr. The Firebase config in the page is meant to be public; access is controlled by the Firestore rules below.

## Firestore rules

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /books/{bookId} {
      allow get, create, update: if bookId.size() == 64;
      match /stories/{storyId} {
        allow read, delete: if bookId.size() == 64;
        allow create, update: if bookId.size() == 64
          && request.resource.data.body is string
          && request.resource.data.body.size() < 200000
          && request.resource.data.title is string
          && request.resource.data.title.size() < 300;
      }
    }
  }
}
```

## Changing the passcode

The passcode decides where the book lives, so a new passcode means a new, empty book. To change it, ask Claude to add a "move book to new passcode" step, or copy the stories over in the Firebase console.
