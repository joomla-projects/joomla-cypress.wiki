Short docu for maintainers about how to create a release.

1. Change the version number in the package.json to the new release
2. Run `npm update --save`
3. Commit with the message "Release x.x.x"
4. Create a new release by creating a new tag
![image](https://github.com/user-attachments/assets/5fff4ef1-cf21-4030-9149-5452f632d759)

The Github action publishes then the release automatically on npmjs.

