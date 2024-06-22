### For development

1.  Ensure that the Redis service unit is active and check the status of the service.
    ```
    $ sudo systemctl start redis.service
    ```
    ```
    $ sudo systemctl status redis.service
    ```

2.  In a separate terminal session, execute the following command to start the endpoint service in an activated virtual environment.
    ```
    $ source venv/bin/activate
    ```
    ```
    (venv) $ syncstar --images $SYNCSTAR_ISOSYAML --source redis://localhost:6379/0 --repair false apim --help 
    ```
    ```
    Usage: syncstar apim [OPTIONS]

      Start the frontend service

    Options:
      -p, --port INTEGER RANGE    Set the port value for the service frontend
                                  endpoints  [default: 8080; 64<=x<=65535]
      -t, --period INTEGER RANGE  Set the period after which the info will be
                                  refreshed  [default: 2; 2<=x<=30]
      --help                      Show this message and exit.
    ```
    ```
    (venv) $ syncstar --images $SYNCSTAR_ISOSYAML --source redis://localhost:6379/0 --repair false apim --port 8080 --period 2
    ```
     - This will start the endpoint service on `port 8080` available across all network interfaces of the host device.  
     - The debug mode for the endpoint service will be disabled and the information would be refreshed after `2 seconds`.  
     - The task scheduling and reporting will be performed on the Redis instance deployed on `redis://localhost:6379/0`.  
     - The images archive configuration file mentioned previously will be used as a source for the live images archive.  

3.  In a separate terminal session, execute the following command to start the worker service in an activated virtual environment
    ```
    $ source venv/bin/activate
    ```
    ```
    (venv) $ syncstar --images $SYNCSTAR_ISOSYAML --source redis://localhost:6379/0 --repair false cell --help 
    ```
    ```
    Usage: syncstar cell [OPTIONS]

      Start the worker service

    Options:
      -p, --proc INTEGER RANGE    Set the number of concurrent worker tasks
                                  allowed  [default: 8; 4<=x<=20]
      -c, --compct INTEGER RANGE  Set the number of completion checks for
                                  termination  [default: 8; 4<=x<=12]
      --help                      Show this message and exit.
    ```
    ```
    (venv) $ syncstar --images $SYNCSTAR_ISOSYAML --source redis://localhost:6379/0 --repair false cell --proc 4 --compct 8
    ```  
     - This will start the worker service that would allow upto `4 concurrent tasks` running at any point in time.  
     - The debug mode for the worker service will be disabled and the processes will perform `8 checks` for long tasks.  
     - The task scheduling and reporting will be performed on the Redis instance deployed on `redis://localhost:6379/0`.  
     - The images archive configuration file mentioned previously will be used as a source for the live images.  

4.  Visit the homepage of the endpoint service using the browser of your choice to get started with using SyncStar.

### For consumption

1.  Ensure that the Redis service unit is active and check the status of the service.
    ```
    $ sudo systemctl start redis.service
    ```
    ```
    $ sudo systemctl status redis.service
    ```

2.  Ensure that the `ss-endpoint` unit file is properly configured before starting the service.
    ```
    $ sudo nano /etc/systemd/system/ss-endpoint.service
    ```
    ```
    $ sudo systemctl enable --now ss-endpoint.service
    ```

3.  Ensure that the `ss-worker` unit file is properly configured before starting the service.
    ```
    $ sudo nano /etc/systemd/system/ss-worker.service
    ```
    ```
    $ sudo systemctl enable --now ss-worker.service
    ```

4.  Visit the homepage of the endpoint service using the browser of your choice to get started with using SyncStar.
    ```
    https://localhost:8080
    ```