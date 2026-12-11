org:=prometheus
proj:=pushgateway

image:
	docker build \
		-t lcr.loongnix.cn/$(org)/$(proj):1.7.0-distroless \
		.

push:
	docker push lcr.loongnix.cn/$(org)/$(proj):1.7.0-distroless

