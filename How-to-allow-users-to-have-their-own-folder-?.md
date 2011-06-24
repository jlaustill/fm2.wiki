1. Go to the file where you are calling the script from and create your user session (unique id or name), and store in a session, eg. $_SESSION['userfoldername']

2. Open your connection file, for example: filemanager.config.php and find the line that looks like: $config['doc_root'] = $_SERVER['DOCUMENT_ROOT'] . 'assets/userfiles/user1';
Now, 'user1' should be flexible, so replace above line with something like the following:
$config['doc_root'] = $_SERVER['DOCUMENT_ROOT'] . '/assets/userfiles/' . $_SESSION['userfoldername'];

3. Then, open your scripts/filemanager.config.js, and make sure the fileRoot looks like:
var fileRoot = '/';

4. Don't forget to add _start() to filemanager.php!

5. that's all!


from [[http://forum.filemanager.corefive.com/topic/allow-different-user-to-have-own-folder-a-simple-hack-that-works#18308000000226001]]