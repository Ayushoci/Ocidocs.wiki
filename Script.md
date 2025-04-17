# Configuring VCN 
resource "oci_core_vcn" "vcn1" {
  cidr_block = "10.3.0.0/16"
  dns_label = "vcn1"
  compartment_id = var.compartment_ocid
  display_name = "vcn1"
}

# Creating a subnet

# Creating 1st Subnet
resource "oci_core_subnet" "example_subnet1" {
#  availability_domain = data.oci_identity_availability_domain.ad1.name
  cidr_block = "10.3.20.0/24"
  display_name = "Subnet1"
  dns_label = "tfsubnet1"
	
  compartment_id = var.compartment_ocid
  vcn_id = oci_core_vcn.vcn1.id
}

# Creating 2nd Subnet
resource "oci_core_subnet" "example_subnet2" {
#  availability_domain = data.oci_identity_availability_domain.ad1.name
  cidr_block = "10.3.21.0/24"
  display_name = "Subnet2"
  dns_label = "tfsubnet2"

  compartment_id = var.compartment_ocid
  vcn_id = oci_core_vcn.vcn1.id
}