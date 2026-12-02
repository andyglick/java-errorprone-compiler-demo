[![DepShield Badge](https://depshield.sonatype.org/badges/andyglick/java-errorprone-compiler-demo/depshield.svg)](https://depshield.github.io)

Java Maven Errorprone Compiler Configuration and Example Demo
=============================================================

Why this project?
-----------------

current as of January 16, 2022

You might expect that configuring yet another Java compiler in Maven
would be trivial. I certainly expected it to be, but that turned out to
be an unwarranted assumption, and given that I had spent far more time
than I had anticipated, I thought that I would explain what I
experienced so that others might gain from what I had stumbled upon.

Developers at Google have created the errorprone compiler with the
intention of producing a compiler which is more strict than the vanilla
javac compiler. There is a source code file, in this project which I
took from the compiler's site, the name of the class is ShortSet.java.
All that you have to do to see that javac allows the erroneous code to
compile and that errorprone catches it is to run the project using maven.

    1st invoke maven using javac "mvn clean test" -- that build will fail 
    during the test phase as the code as written compiles, but then produces a
    RuntimeException

    2nd invoke maven using the errorprone compiler "mvn clean test-compile -P
    errorprone" -- in that build the error prone compiler detects the
    coding error and fails the build  -- brilliant

Configuration details:

It turns out that the compiler that actually gets used by the
maven-compiler-plugin is configurable, but how to configure the actual
compiler that you might use isn't trivially obvious to the casual
observer. In the case of the error prone compiler, there are a number of
jars from the error prone project, and as is often the case with maven
supplied plugins, there are a number of plexus jars that are required.
The relationship between the maven and the plexus projects is probably a
rant for a different day -- HEH!

This is the example code:

    package org.zrgs 
    import org.junit.Test;

    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;

    import java.lang.invoke.MethodHandles;
    import java.util.HashSet;
    import java.util.Set;

    import static org.assertj.core.api.Assertions.assertThat;

    /**
     * ShortSetTest is a demonstration class to show what kinds of problems the errorprone
     * compiler can identify and report with existing Java code
     *
     * the code below compiles with javac, but fails compilation when using the error prone compiler
     *
     * what doesn't compile under error prone is the statement
     *
     * s.remove(i - 1);
     *
     * as it resolves to int and not to short
     */
    public class ShortSetTest
    {
      private static final Logger log = LoggerFactory.getLogger(MethodHandles.lookup().lookupClass());

      @Test
      public void testShortSet()
      {

        Set<Short> s = new HashSet<>();

        for (short i = 0; i < 100; i++)
        {
          s.add(i);
          s.remove(i - 1);
        }

        log.info("the size  of the set is " + s.size());

        assertThat(s.size()).isEqualTo(1);
      }
    }

javac allows the code to compile and errorprone rejects the code,
produces an error message and causes the build to fail.

    [INFO] -------------------------------------------------------------
    [ERROR] COMPILATION ERROR : 
    [INFO] -------------------------------------------------------------
    [ERROR] /Users/andy/java/java-errorprone/java-errorprone-compiler-demo/src/test/java/org/zrgs/errorprone/ShortSetTest.java:
    [39,15] [CollectionIncompatibleType] Argument 'i - 1' should not be passed to this method; 
    its type int is not compatible with its collection's type argument Short
    (see http://errorprone.info/bugpattern/CollectionIncompatibleType)
    [INFO] 1 error

That's it -- pretty short and sweet.

I created this github project because it took me quite a while to work
out how to configure the errorprone compiler within the context of the
maven-compiler-plugin's configuration.

The plexus `javac-with-errorprone` compiler that this project originally
used (plexus-compiler-javac-errorprone plus plexus-compiler-api,
plexus-compiler-manager and plexus-utils as dependencies of the compiler
plugin) no longer works with current JDKs: it ships its own old javac,
which rejects `-source/-target 11` with "invalid target release: 11".
Error Prone is now run the way its documentation recommends, as a javac
plugin loaded from `annotationProcessorPaths`. On JDK 16 and later javac's
internals are encapsulated, so the compiler is forked and handed the
`--add-exports`/`--add-opens` flags Error Prone needs. Those flags are also
accepted by JDK 11.

[The errorprone compiler's site](https://errorprone.info/)
([installation notes](https://errorprone.info/docs/installation))

    <profile>
      <id>errorprone</id>
      <build>
        <plugins>
          <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
              <fork>true</fork>
              <compilerArgs>
                <arg>-XDcompilePolicy=simple</arg>
                <arg>-Xplugin:ErrorProne</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.main=ALL-UNNAMED</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.model=ALL-UNNAMED</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.processing=ALL-UNNAMED</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED</arg>
                <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED</arg>
                <arg>-J--add-opens=jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED</arg>
                <arg>-J--add-opens=jdk.compiler/com.sun.tools.javac.comp=ALL-UNNAMED</arg>
              </compilerArgs>
              <annotationProcessorPaths>
                <path>
                  <groupId>com.google.errorprone</groupId>
                  <artifactId>error_prone_core</artifactId>
                  <version>${errorprone.compiler.version}</version>
                </path>
              </annotationProcessorPaths>
            </configuration>
          </plugin>
        </plugins>
      </build>
    </profile>

The default (no profile) build uses plain javac, so `mvn clean test`
compiles the code and then fails in the test phase as described above.
Checked with Maven 3.9.9 on JDK 11 and JDK 17, errorprone 2.10.0.
