# 打包命令
```bash
mvn -Prelease-nacos -DskipTests clean install -U

mvn -Prelease-nacos "-Drat.skip=true" "-DskipTests" clean install -U
```
