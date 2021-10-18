# Create an instance with class finder helper :
`
    var location = Path.Combine(Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location) ?? "","App.WebUI.dll");
    public static readonly IReadOnlyList<BzClassInfo> Permissions = Bz.ClassFinder.Helper.GetClassAndMethods(location).ToList();
`

# How to use attribute:

    [BzDescription("Locations")]
    public class LocationsController : BaseAdminController
    {
        private readonly ILocationService _locationService;

        public LocationsController(ILocationService stateService)
        {
            _locationService = stateService;
        }

        [BzDescription("Location List")]
        public async Task<IActionResult> Index()
        {           
            return View(_locationService.GetAll(id));
        }

        [BzDescription("Create Location")]
        public async Task<IActionResult> Create(int? id)
        {
            return View();
        }       
    }