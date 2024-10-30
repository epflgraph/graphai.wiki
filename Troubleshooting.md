This page presents some common GraphAI errors that are not caused by bugs in the code, but rather by configuration or server issues, along with their solutions. All solutions assume that the server is running on Ubuntu, but usually you can swap out "systemctl" for "brew services" if running on MacOS.

# RabbitMQ and Redis

GraphAI uses Celery with Redis as its results backend and RabbitMQ as its message broker. If either of these is not running or badly configured, the server will refuse to start.

## `kombu` connection refused error

* Error: `kombu.exceptions.OperationalError: [Errno 61] Connection refused`
* Cause: Most likely, the RabbitMQ service is not running.
* **Solution**: `systemctl —user start rabbitmq-server`

## "Not able to persist to disk" error
* Error:

```/data/venvs/test_venv/lib/python3.11/site-packages/celery/app/trace.py:686: RuntimeWarning: Exception raised outside body: ResponseError('Command # 1 (SETEX celery-task-meta-2e5b1842-1f49-449a-bc14-1903dd5ad55f 10800 \x04\x00\x00\x00\x00\x00\x00\x00}(\x06status\x07STARTED\x06result}(\x03pidJ&\x00\x08hostname\x17workerHigh@/home/ubuntuu\ttracebackN\x08children]\tdate_doneN\x04name\x0ctext_10.init\x04args)\x06kwargs}\x06workerh\x07\x07retriesK\x00\x05queue\x07text_10\x07task_id$2e5b1842-1f49-449a-bc14-1903dd5ad55fu.) of pipeline caused error: MISCONF Redis is configured to save RDB snapshots, but it is currently not able to persist on disk. Commands that may modify the data set are disabled, because this instance is configured to report errors during writes if RDB snapshotting fails (stop-writes-on-bgsave-error option). Please check the Redis logs for details about the RDB error.')```

* Cause: You probably updated redis-server without restarting its service.
* **Solution**: `systemctl —user restart redis-server`

