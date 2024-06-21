### For development

1.  Install the supported version of Python, Virtualenv, Poetry, Redis and CoreUtils on your Fedora Linux installation.
    ```
    $ sudo dnf install python3 python3-virtualenv poetry
    ```
    ```
    $ sudo dnf install redis coreutils util-linux
    ```

2.  Clone the repository to your local storage and make it your present working directory.
    ```
    $ git clone https://github.com/gridhead/syncstar.git
    ```
    ```
    $ cd syncstar
    ```

3.  Establish a virtual environment within the project and activate it for installing dependencies.
    ```
    $ virtualenv venv
    ```
    ```
    $ source venv/bin/activate
    ```

4.  Check the validity of the project configuration and install the dependencies from the lockfile.
    ```
    (venv) $ poetry check
    ```
    ```
    (venv) $ poetry install
    ```

### For consumption

#### From COPR 

This method of installation is **strongly recommended**, but it can only work on Fedora Linux installations.

1.  Install the COPR repository of the project by executing the following command.
    ```
    $ sudo dnf copr enable t0xic0der/syncstar
    ```

2.  Install the package from the newly enabled COPR repository after updating.
    ```
    $ sudo dnf install syncstar
    ```

3.  Configure the service unit files for the endpoint service and worker service to the system services directory.
    ```
    $ sudo wget https://raw.githubusercontent.com/gridhead/syncstar/main/syncstar/system/endpoint.service -O /etc/systemd/system/ss-endpoint.service
    ```
    ```
    $ sudo wget https://raw.githubusercontent.com/gridhead/syncstar/main/syncstar/system/worker.service -O /etc/systemd/system/ss-worker.service
    ```

4.  Enable the service unis for the endpoint service and worker services.
    ```
    $ sudo systemctl enable ss-endpoint.service
    ```
    ```
    $ sudo systemctl enable ss-worker.service
    ```

#### From PyPI

This method of installation is **strongly discouraged**, but it can work on most GNU/Linux distributions.

1.  Install the supported version of Python, Python Package Installer, Redis, CoreUtils and Util Linux on your installation.
    ```
    $ sudo dnf install python3 python3-virtualenv python3-pip
    ```
    ```
    $ sudo dnf install redis coreutils util-linux
    ```

2.  Elevate the privileges to the superuser level and install the `syncstar` package from Python Package Index.
    ```
    $ sudo -s
    ```
    ```
    # pip3 install syncstar
    ```

3.  Configure the service unit files for the endpoint service and worker service to the system services directory.
    ```
    $ sudo wget https://raw.githubusercontent.com/gridhead/syncstar/main/syncstar/system/endpoint.service -O /etc/systemd/system/ss-endpoint.service
    ```
    ```
    $ sudo wget https://raw.githubusercontent.com/gridhead/syncstar/main/syncstar/system/worker.service -O /etc/systemd/system/ss-worker.service
    ```

4.  Enable the service unis for the endpoint service and worker services.
    ```
    $ sudo systemctl enable ss-endpoint.service
    ```
    ```
    $ sudo systemctl enable ss-worker.service
    ```