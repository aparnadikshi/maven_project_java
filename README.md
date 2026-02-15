Clean Lifecycle

Used to remove files generated during previous builds.

Deletes the target/ directory.

Ensures the project starts from a fresh state.

Prevents conflicts caused by old compiled files.

Has one main phase: clean.

Command used: mvn clean.

Does not compile, test, or package the project.

Usually executed before running a new build.



Default Lifecycle

Responsible for building and managing the project.

Compiles the source code.

Runs unit tests.

Packages the project into JAR or WAR files.

Can install the artifact into the local repository.

Can deploy the artifact to a remote repository.

Important phases include: validate, compile, test, package, install, deploy.

Command example: mvn package (runs all phases up to package automatically).
