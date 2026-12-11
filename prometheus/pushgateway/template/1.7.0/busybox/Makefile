org:=prometheus
proj:=pushgateway

image:
	docker build \
		-t lcr.loongnix.cn/$(org)/$(proj):1.7.0-busybox \
		.

push:
	docker push lcr.loongnix.cn/$(org)/$(proj):1.7.0-busybox

