`easy_sast` uses Python's `logging` facility to write logs to a `StreamHandler` handler.  The default configuration is documented [here](Configuring-easy_sast#default-configurations).

Log levels can be configured via the [config file](Configuring-easy_sast#configuration-file) or a [command line argument](https://github.com/SeisoLLC/easy_sast/blob/master/README.md#usage).

For advanced logging configurations, consider using a Docker [logging driver](https://docs.docker.com/config/containers/logging/configure/), or modify the [root logger](https://docs.python.org/3/library/logging.html#logging.Logger.propagate) created in `main.py`.