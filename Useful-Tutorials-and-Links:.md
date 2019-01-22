Welcome to the 401-midterm wiki!

[How to create and publish NPM Packages](https://www.youtube.com/watch?v=rTsz09zRuTU) -codedamn
* `npm init`, add details
* create documentation
* add desired content
* `npm adduser` to login and verify email address
* `npm publish` to publish 
### populate file directories:
[fs.mkdir](https://nodejs.org/api/fs.html#fs_fs_mkdir_path_options_callback)
* this appears to be the mehtodology we'd use to populate our scaffold / build for new app
```
// Creates /tmp/a/apple, regardless of whether `/tmp` and /tmp/a exist.
fs.mkdir('/tmp/a/apple', { recursive: true }, (err) => {
  if (err) throw err;
});
```
* as we build for each user, we need to scaffold files (code example above), then populate the scaffold with necessary content.
```
const fs = require('fs');

// destination.txt will be created or overwritten by default.
fs.copyFile('source.txt', 'destination.txt', (err) => {
  if (err) throw err;
  console.log('source.txt was copied to destination.txt');
});
```


