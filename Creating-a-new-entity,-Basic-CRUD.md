* Add Entity and View models in Models project
Under Entity: 
* Add empty constructor
* Add constructor for adding the FAQ into DB
* Add properties (might include Guid ID)

In View Model:
* Add a AddVM, UpdateVM and a general VM. There might be more depending on the functionality. (Set required/Key if needed)
* For the general View Model, there will need to be a constructor. No required/Key is needed here.

In Repository:
* Inside DBContext, create a Dbset.
```
        public DbSet<FAQ> FAQs => Set<FAQ>(); 
```
* Create an interface, inside the interface: 
```
        void Create(FAQ entity);
        Task<List<FAQ>> GetAll();
        Task<FAQ> GetById(Guid id);
        void Update(FAQ entity);
        void Delete(FAQ entity);   
```
* Create a class for implementation and inherit the interface to this class and create a dependency on DBContext.
```
        private readonly MKPFYDbContext _context;
        public FAQRepository(MKPFYDbContext context)
        {
            _context = context;
        }
        public void Create(FAQ entity)
        {
            _context.Add(entity);
        }
        public async Task<FAQ> GetById(Guid id)
        {
            var result = await _context.FAQs.FirstAsync(i => i.Id == id);
            return result;
        }
        public async Task<List<FAQ>> GetAll()
        {
            var results = await _context.FAQs.ToListAsync();
            return results;
        }
        public void Update(FAQ entity)
        {
            _context.Update(entity);
        }
        public void Delete(FAQ entity)
        {
            _context.Remove(entity);
        }
```
* In IUnitOfWork:
```
        IFAQRepository FAQs { get; }
```
* In UnitOfWork:
```
        private IFAQRepository _faqRepository;
```
```
        public IFAQRepository FAQs
        {
            get
            {
                if (_faqRepository == null)
                    _faqRepository = new FAQRepository(_context);
                return _faqRepository;
            }
        }
```
In Service:
* Create an Interface.
```
        Task<FAQVM> Create(FAQaddVM src);
        Task<FAQVM> GetById(Guid Id);
        Task<List<FAQVM>> GetAll();
        Task<FAQVM> Update(FAQupdateVM src);
        Task Delete(Guid Id);
```
* Create a class and inherit the interface
```
        private readonly IUnitOfWork _uow;

        public FAQService(IUnitOfWork uow)
        {
            _uow = uow;
        }

        public async Task<FAQVM> Create(FAQaddVM src)
        {
            var newEntity = new FAQ(src);

            _uow.FAQs.Create(newEntity);
            await _uow.SaveAsync();

            var model = new FAQVM(newEntity);

            return model;
        }

        public async Task<FAQVM> GetById(Guid id)
        {
            var result = await _uow.FAQs.GetById(id);
            var model = new FAQVM(result);
            return model;
        }
        public async Task<List<FAQVM>> GetAll()
        {
            var results = await _uow.FAQs.GetAll();
            var models = results.Select(faqs => new FAQVM(faqs)).ToList();
            return models;
        }
        public async Task<FAQVM> Update(FAQupdateVM src)
        {
            //read
            var entity = await _uow.FAQs.GetById(src.Id);
            //perform
            entity.Title = src.Title;
            entity.Description = src.Description;
            //write
            _uow.FAQs.Update(entity);
            await _uow.SaveAsync();
            //return the FAQ to front end
            var model = new FAQVM(entity);
            return model;
        }
        public async Task Delete(Guid id)
        {
            var entity = await _uow.FAQs.GetById(id);
            _uow.FAQs.Delete(entity);
            await _uow.SaveAsync();
        }
```
* Add dependency in Program.cs
```
    builder.Services.AddScoped<IFAQService, FAQService>();
```
In API project:
* Create an empty API controller
* Add endpoints inside the controller
```
private readonly IFAQService _faqService;

        public FAQController(IFAQService faqService)
        {
            _faqService = faqService;
        }

        [HttpPost]
        public async Task<ActionResult<FAQVM>> Create([FromBody] FAQaddVM data)
        {
            try
            {
                // Have the service create the new FAQ
                var result = await _faqService.Create(data);

                // Return a 200 response with the FAQVM
                return Ok(result);
            }
            catch (DbUpdateException)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Unable to contact the database" });
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }

        [HttpGet("{id}")]
        public async Task<ActionResult<FAQVM>> GetById([FromRoute] Guid id)
        {
            try
            {
                // Have the service create the new FAQ
                var result = await _faqService.GetById(id);

                // Return a 200 response with the FAQVM
                return Ok(result);
            }
            catch (DbUpdateException)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Unable to contact the database" });
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }

        [HttpGet]
        public async Task<ActionResult<List<FAQVM>>> GetAll()
        {
            try
            {
                // Have the service create the new FAQ
                var result = await _faqService.GetAll();

                // Return a 200 response with the FAQVM
                return Ok(result);
            }
            catch (DbUpdateException)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Unable to contact the database" });
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }

        [HttpPut]
        public async Task<ActionResult<FAQVM>> Update([FromBody] FAQupdateVM data)
        {
            try
            {
                // Have the service create the new FAQ
                var result = await _faqService.Update(data);

                // Return a 200 response with the FAQVM
                return Ok(result);
            }
            catch (DbUpdateException)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Unable to contact the database" });
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }

        [HttpDelete("{id}")]
        public async Task<ActionResult> Delete([FromRoute] Guid id)
        {
            try
            {
                await _faqService.Delete(id);

                // Return a 200 response
                return Ok();
            }
            catch (DbUpdateException)
            {
                return StatusCode(StatusCodes.Status500InternalServerError, new { message = "Unable to contact the database" });
            }
            catch
            {
                return BadRequest(new { message = "Unable to delete the requested Listing" });
            }
        }
```

* Run a migration

