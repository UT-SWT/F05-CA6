# Exercise 6: To-Do List Application

This project is a local application built with Java 17 and Spring Boot 3. Both the Persian user interface and the API are served from the same server, and data is stored only in memory—so shutting down the server will clear the list.

## Prerequisites

- JDK 17 is installed, and `java -version` and `javac -version` report version 17.
- Google Chrome is installed.
- Postman is installed.
- An internet connection is required for the first run so Maven and the project dependencies can be downloaded. Selenium Manager may also need internet access on the first test run to download ChromeDriver.

Maven does not need to be installed separately; the Maven Wrapper files are included in the repository.

## Running the Application

Open the first terminal in the project root directory and start the server. Keep this terminal open until all checks are finished.

| Operating System | Command |
| --- | --- |
| Linux and macOS | `./mvnw spring-boot:run` |
| Windows (PowerShell) | `.\mvnw.cmd spring-boot:run` |

Once the application is up, open the page at:

`http://localhost:8080`

## API Endpoints

### Get Page

- Method: `GET`
- URL: `http://localhost:8080/`
- Response: The to-do list page with status `200`.

### Get All Tasks

- Method: `GET`
- URL: `http://localhost:8080/tasks`
- Response: Status `200` and a JSON array. An empty array (`[]`) is returned at startup.

### Add Task

- Method: `POST`
- URL: `http://localhost:8080/tasks`
- In Postman, select `raw` for the body type and `JSON` for the format.

Example valid body:

```json
{
  "title": "خرید کتاب"
}
```

A successful response returns status `201` and the created task object containing `id` and `title`. Leading and trailing whitespace in the title is trimmed. Duplicate titles are allowed.

Example invalid body for testing error responses:

```json
{
  "title": "   "
}
```

An empty title, a whitespace-only title, a missing title, or a non-string value is rejected with status `400` and the following response, without modifying the list:

```json
{
  "error": "Title is required"
}
```

### Delete Task

- Method: `DELETE`
- Example URL: `http://localhost:8080/tasks/1`
- On successful deletion, the response is `204` with no body.
- If the numeric ID does not exist in the list, the response is `404` as follows:

```json
{
  "error": "Task not found"
}
```

IDs start at 1 and increment sequentially; deleting a task does not reuse its ID.

## Verifying with Postman and Browser

1. Start the server in the first terminal and keep it open.
2. Test the three API endpoints (`GET /tasks`, `POST /tasks`, and `DELETE /tasks/{id}`) in Postman. Use a JSON body for `POST`.
3. Open or refresh the page to pick up changes made from Postman.
4. Add a task in the browser and then delete that same task. The browser and Postman lists are connected to the same in-server data.

## Browser Testing with Selenium

Prepared file for writing the test:

`src/test/java/todo/TaskUiTest.java`

Setting up `ChromeDriver`, creating a 5-second `WebDriverWait`, and closing the browser are already provided. The student must write the test body in the designated location: opening the page, adding a task, verifying the result, deleting the same task, and verifying the deletion result.

After writing the test, run it in a second terminal from the project root directory:

| Operating System | Command |
| --- | --- |
| Linux and macOS | `./mvnw test` |
| Windows (PowerShell) | `.\mvnw.cmd test` |

To run an initial compilation check of the test code without executing the browser test, use:

```bash
./mvnw test-compile
```

On Windows:

```powershell
.\mvnw.cmd test-compile
```

**Note:** The browser test will not run until you add the `@Test` method. The test must be run after starting the server and while the server is still running.
