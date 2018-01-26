BravoFinder library is lightweight. On *nix, you `make install` it, then `#include <bfinder/bfinder.h>`.

# Class `bf::DataSet`

## Constructor
For each navigation data cycle, you should create a `DataSet` object. The constructor requires no argument.

## `void bf::DataSet::SetDataPath(const std::string &s)`
You must invoke this method before any other operation. The root directory (contains `NAVDATA` and `SIDSTARS`, case-sensitive) of a data cycle should be passed as a string. Tailing slash (`/` or `\` (Windows)) is optional.

## `void bf::DataSet::Initialize(void)`
You should invoke this once before route calculations. A `std::runtime_error` exception will be thrown if the navigation dataset is incomplete or invalid.

## `std::shared_ptr<bf::Result> bf::DataSet::FindRoute(const string &departure, const string &arrival)`
We'll introduce the return type `bf::Result` later. 

`departure` and `arrival` should be represented as ICAO code, case-insensitive. 
* Missing `SIDSTARS/ICAO.txt`: throwing `std::runtime_error`
* The ICAO doesn't exist in `NAVDATA/airports.dat`: throwing `std::invalid_argument`