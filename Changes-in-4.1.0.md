# Bndtools 4.0.0

* For Bnd 4.1.0 changes, see <https://github.com/bndtools/bnd/wiki/Changes-in-4.1.0>.

## Enhancements

* In the classpath container, Bndtools 4.1 will now configure items from the `-testpath` as **Visible only for test sources** and **Without test code** which is now supported by Eclipse Photon. See http://www.eclipse.org/photon/noteworthy/index.php#java-views-and-dialogs.

    So you will need to mark your test source folders as **Contains test sources**. For example,  in `.classpath`:
    ```xml
	<classpathentry kind="src" output="bin_test" path="test">
		<attributes>
			<attribute name="test" value="true"/>
		</attributes>
	</classpathentry>

    ```

## Backwards compatibility

* On Eclipse Photon or later, when using `-testpath`, you will need to mark your test source folders as **Contains test sources** so they can access the `-testpath` entries as they are now marked as **Visible only for test sources** and **Without test code**.

## Known Issues

* None at this time.
