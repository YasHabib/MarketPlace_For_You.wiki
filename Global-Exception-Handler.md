* Create a new Class Library project from Solutions
* Name it *ProjectName*.Shared
* Set dependency with Repository and Service layers.
* Ensure the directory is pointed to inside the project folder along with Api,Model, Repo and Service instead of root folder.
* Create a new folder "Exception" inside the new class library project
* Create a class named "NotFoundException.cs" inside the Exception folder and inherit it from Exception
* Create a constructor of "NotOundException" (Empty and base)
```
        public NotFoundException() { }

        public NotFoundException(string message):
            base(message)
        {

        }
```
Add the following under API calls where applicable
```
            catch(NotFoundException ex)
            {
                return NotFound(new { Message = ex.Message });
            }
            catch(Exception ex)
            {
                return StatusCode(500, new { Message = "Unknown error" });
            }
```

* Create a custom Middleware in *projectname*.Api by creating a folder named Middleware, they'll be used by the pipeline under Program.cs
* Create a class called GlobalExceptionHandler.cs
* Add this common line that goes in every middleware
```
        private readonly RequestDelegate _next;
        public GlobalExceptionHandler(RequestDelegate next)
        {
            _next = next;
        }
```

* Add the following method after it, this will call _next when ready to continue to next pipeline step
Code before _next call will be processsed when the pipeline is handing the initial request
Code after _next call ill be processed when the pipeline is handling the response
```
        public async Task Invoke(HttpContext context)
        {

        }
```
* 










