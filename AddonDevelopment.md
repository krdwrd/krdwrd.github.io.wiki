# KrdWrd AddOn Development

## Get the Source

Get a fresh SVN checkout, only the !AddOn:
```
cd <somedir>
svn co https://krdwrd.org/svn/trunk/src/addon krdwrd
```

Use it directly as Firefox !AddOn:
```
linux: cd ~/.mozilla/firefox/<profile>/extensions
OSX:   cd ~/Library/Application\ Support/Firefox/Profiles/<profile>/extensions

ln -s <somedir>/krdwrd krdwrd@krdwrd.org
```

*(the location of your [http://kb.mozillazine.org/Profile_folder Profile
Folder] may vary)*

## Testing

[The Test Protocol](TestProtocol) specifies steps for manually testing the
[Add-on](AddOn).
Upon successful test runs, versioning information is collected in [Test
Results](TestResults).

## Releasing

1. freeze the repository by announcement to other comitters
1. get a clean checkout of the repository
1. `make clean && make` to generate a new xpi
1. use this xpi to [test](TestProtocol) on all target platforms as listed in
   [Test Results](TestResults)
1. when finding release critical bugs, fix them and go back to 2
1. extract major developments with relevance to the user from the svn logs
   since the last release and write up update information for the AddOn update
   dialog and commit
1. get another fresh checkout (for updating the current revision number)
1. `make clean && make`
1. deploy xpi
1. test auto updater; if fails, fix and go back to 2
1. commit the version bump
1. tag last commit as release

## General Docs

* Pretty complete [guide on JavaScript 1.5](http://developer.mozilla.org/en/docs/Core_JavaScript_1.5_Guide)
  from MDC.
* The same for [XBL](http://developer.mozilla.org/en/docs/XBL:XBL_1.0_Reference), 
  Gecko's binding language

''many tickets have valuable resources attached to them for more specific
problems. use the trac search to reach out for them.''
