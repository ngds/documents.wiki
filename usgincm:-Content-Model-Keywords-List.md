##Using the usgincm: prefix

Metadata for content models have an additional keyword that places them into the NGDS faceted search list using the usgincm: prefix. Metadata may include one or more content model keywords that apply. Content Models and summaries can be found at http://schemas.usgin.org/models/. 
  
##Using the usgincm:keywords in metadata for publishing tier 3 data from harvest into NGDS main CKAN aggregator  

[usginmodelsAPI](https://github.com/usgin/usginmodels) will be modified to include a look-up for the keywords based on the content model coded in the metadata record. See [usginmodels.get_model(uri)](https://github.com/usgin/usginmodels#usginmodelsget_modeluri).  
  


##List of content models with usgincm: prefix.  Keywords are not case sensitive.

* usgincm:Quaternary Fault
* usgincm:Abandoned Mines
* usgincm:Active Fault
* usgincm:Aqueous Chemistry.WaterQuality
* usgincm:Aqueous Chemistry.CommonAnalytes
* usgincm:Aqueous Chemistry.BaseMetals
* usgincm:Aqueous Chemistry.MajorDissolvedConstituents
* usgincm:Aqueous Chemistry.MinorDissolvedConstituents
* usgincm:Aqueous Chemistry.Nitrogen
* usgincm:Aqueous Chemistry.WaterDissolvedGas
* usgincm:Aqueous Chemistry.FreeGas
* usgincm:Aqueous Chemistry.WaterIsotopes
* usgincm:Aqueous Chemistry.GasIsotopes
* usgincm:Aqueous Chemistry.IsotopesDissolved
* usgincm:Aqueous Chemistry.SingleAnalyte
* usgincm:Aqueous Chemistry.MineralRecoveryBrine
* usgincm:Borehole Lithology Intercepts
* usgincm:Borehole Lithology Interval Feature
* usgincm:Borehole Temperature Observation
* usgincm:Contour Lines
* usgincm:Direct Use Feature
* usgincm:Shear Displacement Structure
* usgincm:Fault Feature 
* usgincm:Fluid Flux Injection and Disposal
* usgincm:Geologic Contact Feature
* usgincm:Geologic Reservoir
* usgincm:Geologic Units
* usgincm:Geothermal Area
* usgincm:Geothermal Metadata Compilation
* usgincm:Geothermal Power Plant Facility
* usgincm:Gravity Stations
* usgincm:Heat Flow
* usgincm:Heat Pump Facility
* usgincm:Hydraulic Properties
* usgincm:Mineral Recovery Brines
* usgincm:Physical Sample
* usgincm:Powell Cummings Geothermometry.GasAnalysis
* usgincm:Powell Cummings Geothermometry.LiquidAnalysis
* usgincm:Power Plant Facilities
* usgincm:Power Plant Production
* usgincm:Radiogenic Heat Production
* usgincm:Rock Chemistry.USeries
* usgincm:Rock Chemistry.Isotopes
* usgincm:Rock Chemistry.TraceElements
* usgincm:Rock Chemistry.WRMajorElements
* usgincm:Rock Chemistry.StableIsotopes
* usgincm:Rock Chemistry.RareEarths
* usgincm:Rock Chemistry.Volatiles
* usgincm:Rock Chemistry.NobleGases
* usgincm:Rock Chemistry.SingleAnalytes
* usgincm:Rock Chemistry.MineralRecoveryBrine
* usgincm:Seismic Event Hypocenter
* usgincm:Thermal Conductivity Observation
* usgincm:Hot Spring Feature
* usgincm:Thermal Spring Feature
* usgincm:Volcanic Vents
* usgincm:Well Fluid Production
* usgincm:Well Header Observation
* usgincm:Well Log Observation
* usgincm:Well Tests
* usgincm:GeoSciML

##Content model URIs
Content model           | Namespace
------------------      | --------------------------------------------------------------------------------
**Abandoned Mines**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/mines/0.3
**Active Fault**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/activefault/1.2
**Aqueous Chemistry**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/aqueouschemistry/1.10
**Borehole Lithology Intercepts**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/bhlithintercept/1.1
**Borehole Lithology Interval Feature**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/bhlithinterval/0.9
**Borehole Temperature Observation**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/boreholetemperature/1.5
**Contour Lines**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/contours/1.0 
**Direct Use Feature**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/directusesite/1.5
**Fluid Flux Injection and Disposal**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/fluidfluxinjection/1.1
**Geologic Contact Feature**| http://xmlns.geosciml.org/geosciml-portrayal/2.0
**Geologic Fault Feature / Shear Displacement Structure**| http://xmlns.geosciml.org/geosciml-portrayal/2.0
**Geologic Reservoir**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/GeologicReservoir/0.2
**Geologic Units**|http://xmlns.geosciml.org/geosciml-portrayal/2.0
**Geothermal Area**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/geothermalarea/0.7
**Geothermal Metadata Compilation**| http://www.isotc211.org/2005/gmd
**Geothermal Power Plant Facility**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/PowerPlantFacility/0.2
**Gravity Stations**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/GravityStation/0.1
**Heat Flow**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/heatflow/1.3
**Heat Pump Facility**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/HeatPumpFacility/0.6
**Hydraulic Properties**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/HydraulicProperties/1.1
**Mineral Recovery Brines**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/MineralRecoveryBrines
**Physical Sample**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/physicalsample/0.8
**Powell and Cumming Geothermometry**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/geothermometry/2.0
**Power Plant Production**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/PowerPlantProduction/1.0
**Radiogenic Heat Production**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/radiogenicheatproduction/0.5
**Rock Chemistry**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/rockchemistry/0.4
**Seismic Event Hypocenter**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/hypocenter/1.7
**Thermal Conductivity Observation**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/thermalconductivity/2.2
**Thermal/Hot Spring Feature**|http://stategeothermaldata.org/uri-gin/aasg/xmlschema/thermalspring/1.8
**Volcanic Vents**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/volcanicvent/1.4
**Well Fluid Production**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/fluidproduction/1.1
**Well Header Observation**|http://stategeothermaldata.org/uri-gin/aasg/xmlschema/wellheader/1.5
**Well Log Observation**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/welllog/0.8
**Well Tests**| http://stategeothermaldata.org/uri-gin/aasg/xmlschema/WellTest/1.0

