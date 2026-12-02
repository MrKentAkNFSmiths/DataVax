# Использование стороннего MCP

Для проверки инструкции контейнерного запуска DataVax выполнили вызов microsoft_docs_search на публичном сервере Microsoft Learn (https://learn.microsoft.com/api/mcp). Запрос: Visual Studio Docker Compose run application stack docker compose up docker-compose.yml.

Сервер вернул раздел «Tutorial: Create multi-container apps with MySQL and Docker Compose». Открытие страницы источника подтвердилось ответом HTTP 200. Рекомендацию запуска через Docker Compose сверили с docker-compose.yml данной копии DataVax.

[Документация Microsoft Learn](https://learn.microsoft.com/visualstudio/docker/tutorials/tutorial-multi-container-app-mysql#run-the-application-stack-with-docker-compose) · [Запрос и исходный ответ](mcp-call.txt)

![Снимок фрагмента фактического вызова и ответа](mcp-result.png)
