.PHONY: image
image:
	docker build -t lcr.loongnix.cn/library/postgres:19.0-forky -t lcr.loongnix.cn/library/postgres:19-forky .

.PHONY: push
push:
	docker push lcr.loongnix.cn/library/postgres:19.0-forky
	docker push lcr.loongnix.cn/library/postgres:19-forky
