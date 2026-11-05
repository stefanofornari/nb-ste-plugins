# ste-nb-plugins

## Update existing projects to a new version

Just update the dependencies and run

```bash
mvn package
git commit -m"publish new versions" . && git push
```

## Add a new module

1. Create the direcotry module and copy in it `pom-template.xml` (renaming it `pom.xml`)
   e.g. `mkdir my-module && cp pom-template.xml my-module/pom.xml`
2. Edit `my-module/pom.xml` replacing the placeholders `[PROJECT_NAME]` and `[PROJECT_VERSION]`
3. Edit `pom.xml` as follows:
   3.1. add `my-module` to `<modules>`
   3.2. optionally set the version property as used in the module pom
   (e.g. <my-module.version>0.0.0</my-module.version>