TAPE 20 · HOME MOVIES — where the childhood clips go

1. Export each clip as MP4 (H.264 video + AAC audio). This plays everywhere, including iPhone Safari.
   Keep the original shape (4:3, 16:9 or portrait) and the original sound. Don't crop them.
2. Put the files in this folder, e.g. 01-first-birthday.mp4, 02-beach.mp4 ...
3. List them, in the order they should play, at the top of the Tape 21 section in index.html:

   const HOME_MOVIES = {
     tape:'20',
     base:'assets/video/tape-21/',
     clips:[
       { file:'01-first-birthday.mp4', title:'First birthday', year:'2006' },
       { file:'02-beach.mp4', title:'At the beach', year:'2008' },
     ],
   };

   title and year are optional; they appear in small type under the screen.

PRIVACY: these are private childhood videos. MP4 files in this folder are ignored by git (see .gitignore),
so they will NOT be uploaded to GitHub or Render by accident. To put them online, host them somewhere that
checks access (private storage with signed links, or a host with password protection) and set
HOME_MOVIES.base to that address. The NFC link alone is not protection.
