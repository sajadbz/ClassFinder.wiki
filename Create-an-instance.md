# Create an instance with class finder helper :
`
var location = Path.Combine(Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location) ?? "","App.WebUI.dll");
public static readonly IReadOnlyList<BzClassInfo> Permissions = Bz.ClassFinder.Helper.GetClassAndMethods(location).ToList();
`