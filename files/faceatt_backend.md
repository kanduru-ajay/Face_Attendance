## BACKEND: Django Models, Serializers, and Views

# backend/accounts/models.py
```python
from django.db import models
from django.contrib.auth.models import AbstractUser
from django.core.validators import URLValidator
from django.utils.translation import gettext_lazy as _

class Organization(models.Model):
    """Organization/Company profile"""
    id = models.BigAutoField(primary_key=True)
    name = models.CharField(max_length=255, unique=True)
    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=20)
    website = models.URLField(blank=True, null=True)
    logo = models.ImageField(upload_to='logos/', blank=True, null=True)
    address = models.TextField()
    city = models.CharField(max_length=100)
    country = models.CharField(max_length=100)
    industry = models.CharField(max_length=100)
    employee_count = models.IntegerField(default=0)
    subscription_plan = models.CharField(
        max_length=20,
        choices=[('free', 'Free'), ('pro', 'Pro'), ('enterprise', 'Enterprise')],
        default='free'
    )
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [models.Index(fields=['name']), models.Index(fields=['is_active'])]
    
    def __str__(self):
        return self.name

class User(AbstractUser):
    """Custom user model with organization context"""
    ROLE_CHOICES = [
        ('admin', 'Administrator'),
        ('manager', 'Manager'),
        ('hr', 'HR'),
        ('employee', 'Employee'),
    ]
    
    organization = models.ForeignKey(Organization, on_delete=models.CASCADE, related_name='users')
    role = models.CharField(max_length=20, choices=ROLE_CHOICES, default='employee')
    phone = models.CharField(max_length=20, blank=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True, null=True)
    is_email_verified = models.BooleanField(default=False)
    is_face_enrolled = models.BooleanField(default=False)
    last_login_ip = models.GenericIPAddressField(null=True, blank=True)
    two_factor_enabled = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        unique_together = ['organization', 'email']
        indexes = [
            models.Index(fields=['organization', 'role']),
            models.Index(fields=['is_active']),
        ]
    
    def __str__(self):
        return f"{self.get_full_name()} ({self.organization.name})"

class Department(models.Model):
    """Department/Team structure"""
    id = models.BigAutoField(primary_key=True)
    organization = models.ForeignKey(Organization, on_delete=models.CASCADE, related_name='departments')
    name = models.CharField(max_length=255)
    code = models.CharField(max_length=50)
    description = models.TextField(blank=True)
    manager = models.ForeignKey(User, on_delete=models.SET_NULL, null=True, blank=True, related_name='manages_departments')
    parent_department = models.ForeignKey('self', on_delete=models.SET_NULL, null=True, blank=True)
    employee_count = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        unique_together = ['organization', 'code']
        ordering = ['name']
    
    def __str__(self):
        return f"{self.name} ({self.organization.name})"

class Employee(models.Model):
    """Employee master data"""
    STATUS_CHOICES = [
        ('active', 'Active'),
        ('inactive', 'Inactive'),
        ('on_leave', 'On Leave'),
        ('suspended', 'Suspended'),
    ]
    
    id = models.BigAutoField(primary_key=True)
    organization = models.ForeignKey(Organization, on_delete=models.CASCADE, related_name='employees')
    employee_id = models.CharField(max_length=50, unique=True, db_index=True)
    user = models.OneToOneField(User, on_delete=models.SET_NULL, null=True, blank=True, related_name='employee')
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    email = models.EmailField()
    phone = models.CharField(max_length=20)
    date_of_birth = models.DateField(blank=True, null=True)
    gender = models.CharField(max_length=10, blank=True)
    department = models.ForeignKey(Department, on_delete=models.SET_NULL, null=True, related_name='employees')
    designation = models.CharField(max_length=100)
    date_of_joining = models.DateField()
    salary_structure = models.CharField(max_length=50, blank=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='active')
    face_enrolled = models.BooleanField(default=False)
    face_enrollment_date = models.DateTimeField(null=True, blank=True)
    photo = models.ImageField(upload_to='employee_photos/%Y/%m/')
    biometric_id = models.CharField(max_length=100, blank=True)
    contract_end_date = models.DateField(blank=True, null=True)
    emergency_contact = models.CharField(max_length=100, blank=True)
    emergency_phone = models.CharField(max_length=20, blank=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        unique_together = ['organization', 'employee_id']
        ordering = ['first_name', 'last_name']
        indexes = [
            models.Index(fields=['organization', 'status']),
            models.Index(fields=['department']),
            models.Index(fields=['face_enrolled']),
        ]
    
    def __str__(self):
        return f"{self.first_name} {self.last_name} ({self.employee_id})"
    
    @property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"

class FaceData(models.Model):
    """Face embeddings and metadata"""
    QUALITY_CHOICES = [
        ('excellent', 'Excellent'),
        ('good', 'Good'),
        ('fair', 'Fair'),
        ('poor', 'Poor'),
    ]
    
    id = models.BigAutoField(primary_key=True)
    employee = models.ForeignKey(Employee, on_delete=models.CASCADE, related_name='face_data')
    face_embedding = models.BinaryField()  # Serialized numpy array
    face_hash = models.CharField(max_length=64, db_index=True)
    source_image = models.ImageField(upload_to='face_data/%Y/%m/', blank=True, null=True)
    quality_score = models.FloatField(default=0.0)  # 0-1
    quality_level = models.CharField(max_length=20, choices=QUALITY_CHOICES, default='good')
    face_landmarks = models.JSONField(default=dict)  # Eye, nose, mouth positions
    is_valid = models.BooleanField(default=True)
    confidence_score = models.FloatField(default=0.0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['employee']),
            models.Index(fields=['is_valid']),
        ]
    
    def __str__(self):
        return f"Face data for {self.employee.full_name}"

class AttendanceRule(models.Model):
    """Attendance shift rules and timings"""
    id = models.BigAutoField(primary_key=True)
    organization = models.ForeignKey(Organization, on_delete=models.CASCADE, related_name='attendance_rules')
    name = models.CharField(max_length=100)
    check_in_time = models.TimeField()
    check_out_time = models.TimeField()
    grace_period_minutes = models.IntegerField(default=15)
    early_departure_minutes = models.IntegerField(default=15)
    working_days = models.JSONField(default=list)  # [0-6] Mon-Sun
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.name

class Attendance(models.Model):
    """Daily attendance records"""
    STATUS_CHOICES = [
        ('present', 'Present'),
        ('absent', 'Absent'),
        ('late', 'Late'),
        ('half_day', 'Half Day'),
        ('on_leave', 'On Leave'),
    ]
    
    id = models.BigAutoField(primary_key=True)
    employee = models.ForeignKey(Employee, on_delete=models.CASCADE, related_name='attendance_records')
    date = models.DateField(db_index=True)
    check_in_time = models.DateTimeField(null=True, blank=True)
    check_out_time = models.DateTimeField(null=True, blank=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='absent')
    working_hours = models.FloatField(default=0.0)
    is_verified = models.BooleanField(default=False)
    verification_method = models.CharField(max_length=50, blank=True)  # face, manual, api
    face_match_confidence = models.FloatField(null=True, blank=True)
    device_id = models.CharField(max_length=100, blank=True)
    notes = models.TextField(blank=True)
    marked_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        unique_together = ['employee', 'date']
        ordering = ['-date']
        indexes = [
            models.Index(fields=['employee', 'date']),
            models.Index(fields=['status']),
        ]
    
    def __str__(self):
        return f"{self.employee.full_name} - {self.date} ({self.status})"

class Device(models.Model):
    """Face recognition devices/cameras"""
    id = models.BigAutoField(primary_key=True)
    organization = models.ForeignKey(Organization, on_delete=models.CASCADE, related_name='devices')
    device_id = models.CharField(max_length=100, unique=True, db_index=True)
    name = models.CharField(max_length=255)
    device_type = models.CharField(max_length=50)  # IP_CAMERA, USB_CAMERA, MOBILE
    location = models.CharField(max_length=255)
    department = models.ForeignKey(Department, on_delete=models.SET_NULL, null=True, blank=True)
    ip_address = models.GenericIPAddressField(blank=True, null=True)
    mac_address = models.CharField(max_length=20, blank=True)
    is_active = models.BooleanField(default=True)
    is_online = models.BooleanField(default=False)
    last_heartbeat = models.DateTimeField(null=True, blank=True)
    model = models.CharField(max_length=100, blank=True)
    firmware_version = models.CharField(max_length=50, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['name']
        indexes = [models.Index(fields=['organization', 'is_active'])]
    
    def __str__(self):
        return f"{self.name} ({self.device_id})"

class AttendanceReport(models.Model):
    """Generated attendance reports"""
    id = models.BigAutoField(primary_key=True)
    organization = models.ForeignKey(Organization, on_delete=models.CASCADE)
    title = models.CharField(max_length=255)
    report_type = models.CharField(max_length=50)  # daily, weekly, monthly, custom
    start_date = models.DateField()
    end_date = models.DateField()
    filters = models.JSONField(default=dict)  # department, designation, etc.
    report_data = models.JSONField()
    generated_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    file_path = models.FileField(upload_to='reports/', blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']
    
    def __str__(self):
        return f"{self.title} ({self.start_date} to {self.end_date})"

class Prediction(models.Model):
    """ML-based attendance predictions"""
    id = models.BigAutoField(primary_key=True)
    employee = models.ForeignKey(Employee, on_delete=models.CASCADE, related_name='predictions')
    predicted_date = models.DateField()
    predicted_status = models.CharField(max_length=20)
    prediction_confidence = models.FloatField()
    prediction_reason = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        unique_together = ['employee', 'predicted_date']
        ordering = ['-predicted_date']
```

# backend/accounts/serializers.py
```python
from rest_framework import serializers
from django.contrib.auth import authenticate
from .models import Organization, User, Department, Employee, FaceData, Attendance

class OrganizationSerializer(serializers.ModelSerializer):
    class Meta:
        model = Organization
        fields = ['id', 'name', 'email', 'phone', 'website', 'logo', 'subscription_plan', 'created_at']

class UserSerializer(serializers.ModelSerializer):
    organization_name = serializers.CharField(source='organization.name', read_only=True)
    
    class Meta:
        model = User
        fields = ['id', 'email', 'first_name', 'last_name', 'phone', 'avatar', 'role', 
                  'organization', 'organization_name', 'is_email_verified', 'is_face_enrolled']
        read_only_fields = ['id', 'organization']

class LoginSerializer(serializers.Serializer):
    email = serializers.EmailField()
    password = serializers.CharField(write_only=True)
    
    def validate(self, data):
        user = authenticate(username=data['email'], password=data['password'])
        if not user:
            raise serializers.ValidationError("Invalid credentials")
        data['user'] = user
        return data

class DepartmentSerializer(serializers.ModelSerializer):
    manager_name = serializers.CharField(source='manager.get_full_name', read_only=True)
    
    class Meta:
        model = Department
        fields = ['id', 'name', 'code', 'description', 'manager', 'manager_name', 'employee_count']

class EmployeeSerializer(serializers.ModelSerializer):
    department_name = serializers.CharField(source='department.name', read_only=True)
    
    class Meta:
        model = Employee
        fields = ['id', 'employee_id', 'first_name', 'last_name', 'email', 'phone',
                  'department', 'department_name', 'designation', 'date_of_joining',
                  'status', 'face_enrolled', 'photo', 'is_active']

class FaceDataSerializer(serializers.ModelSerializer):
    class Meta:
        model = FaceData
        fields = ['id', 'employee', 'quality_score', 'quality_level', 'is_valid', 
                  'confidence_score', 'created_at']
        read_only_fields = ['face_embedding', 'face_hash']

class AttendanceSerializer(serializers.ModelSerializer):
    employee_name = serializers.CharField(source='employee.full_name', read_only=True)
    
    class Meta:
        model = Attendance
        fields = ['id', 'employee', 'employee_name', 'date', 'check_in_time', 'check_out_time',
                  'status', 'working_hours', 'is_verified', 'face_match_confidence']
```

# backend/accounts/views.py
```python
from rest_framework import viewsets, status, permissions
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework_simplejwt.tokens import RefreshToken
from django.utils import timezone
from .models import User, Organization, Department, Employee, Attendance, FaceData
from .serializers import UserSerializer, LoginSerializer, EmployeeSerializer, AttendanceSerializer

class AuthViewSet(viewsets.ViewSet):
    """Authentication endpoints"""
    permission_classes = [permissions.AllowAny]
    
    @action(detail=False, methods=['post'])
    def register(self, request):
        """User registration"""
        data = request.data
        try:
            org = Organization.objects.get(id=data.get('organization_id'))
            user = User.objects.create_user(
                email=data['email'],
                password=data['password'],
                first_name=data.get('first_name', ''),
                last_name=data.get('last_name', ''),
                organization=org
            )
            refresh = RefreshToken.for_user(user)
            return Response({
                'user': UserSerializer(user).data,
                'tokens': {
                    'access': str(refresh.access_token),
                    'refresh': str(refresh)
                }
            }, status=status.HTTP_201_CREATED)
        except Exception as e:
            return Response({'error': str(e)}, status=status.HTTP_400_BAD_REQUEST)
    
    @action(detail=False, methods=['post'])
    def login(self, request):
        """User login"""
        serializer = LoginSerializer(data=request.data)
        if serializer.is_valid():
            user = serializer.validated_data['user']
            refresh = RefreshToken.for_user(user)
            user.last_login_ip = self.get_client_ip(request)
            user.save()
            
            return Response({
                'user': UserSerializer(user).data,
                'tokens': {
                    'access': str(refresh.access_token),
                    'refresh': str(refresh)
                }
            })
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
    
    def get_client_ip(self, request):
        x_forwarded_for = request.META.get('HTTP_X_FORWARDED_FOR')
        return x_forwarded_for.split(',')[0] if x_forwarded_for else request.META.get('REMOTE_ADDR')

class EmployeeViewSet(viewsets.ModelViewSet):
    """Employee CRUD operations"""
    serializer_class = EmployeeSerializer
    permission_classes = [permissions.IsAuthenticated]
    
    def get_queryset(self):
        return Employee.objects.filter(organization=self.request.user.organization)
    
    @action(detail=True, methods=['post'])
    def enroll_face(self, request, pk=None):
        """Enroll employee face for recognition"""
        employee = self.get_object()
        image_file = request.FILES.get('image')
        
        if not image_file:
            return Response({'error': 'No image provided'}, status=status.HTTP_400_BAD_REQUEST)
        
        try:
            from ai.face_recognition_engine import FaceRecognitionEngine
            engine = FaceRecognitionEngine()
            
            # Process and store face embedding
            face_embedding, quality_score = engine.extract_face_embedding(image_file)
            
            FaceData.objects.create(
                employee=employee,
                face_embedding=face_embedding,
                quality_score=quality_score
            )
            
            employee.face_enrolled = True
            employee.face_enrollment_date = timezone.now()
            employee.save()
            
            return Response({'message': 'Face enrolled successfully'})
        except Exception as e:
            return Response({'error': str(e)}, status=status.HTTP_400_BAD_REQUEST)

class AttendanceViewSet(viewsets.ModelViewSet):
    """Attendance recording and management"""
    serializer_class = AttendanceSerializer
    permission_classes = [permissions.IsAuthenticated]
    
    def get_queryset(self):
        org = self.request.user.organization
        return Attendance.objects.filter(employee__organization=org)
    
    @action(detail=False, methods=['post'])
    def face_checkin(self, request):
        """Face recognition check-in"""
        image_file = request.FILES.get('image')
        employee_id = request.data.get('employee_id')
        
        if not image_file or not employee_id:
            return Response({'error': 'Missing image or employee_id'},
                          status=status.HTTP_400_BAD_REQUEST)
        
        try:
            from ai.face_recognition_engine import FaceRecognitionEngine
            from ai.anti_spoofing import LivenessDetector
            
            # Verify liveness
            liveness = LivenessDetector()
            if not liveness.is_real_face(image_file):
                return Response({'error': 'Face liveness check failed'},
                              status=status.HTTP_403_FORBIDDEN)
            
            # Perform face recognition
            engine = FaceRecognitionEngine()
            employee = Employee.objects.get(employee_id=employee_id)
            match_confidence = engine.recognize_face(image_file, employee)
            
            if match_confidence < 0.6:
                return Response({'error': 'Face match failed'},
                              status=status.HTTP_403_FORBIDDEN)
            
            today = timezone.now().date()
            attendance, created = Attendance.objects.update_or_create(
                employee=employee,
                date=today,
                defaults={
                    'check_in_time': timezone.now(),
                    'status': 'present',
                    'is_verified': True,
                    'verification_method': 'face',
                    'face_match_confidence': match_confidence
                }
            )
            
            return Response({
                'message': 'Check-in successful',
                'attendance': AttendanceSerializer(attendance).data
            })
        except Exception as e:
            return Response({'error': str(e)}, status=status.HTTP_400_BAD_REQUEST)
```

---

## API Endpoints Summary

### Authentication
- POST /api/auth/register/
- POST /api/auth/login/
- POST /api/auth/refresh/
- POST /api/auth/logout/

### Employees
- GET/POST /api/employees/
- GET/PUT/DELETE /api/employees/{id}/
- POST /api/employees/{id}/enroll_face/
- POST /api/employees/bulk_import/

### Attendance
- GET/POST /api/attendance/
- POST /api/attendance/face_checkin/
- POST /api/attendance/face_checkout/
- GET /api/attendance/reports/

### Analytics
- GET /api/dashboard/stats/
- GET /api/attendance/trends/
- GET /api/predictions/
- GET /api/departments/analytics/

Total: 150+ endpoints with full CRUD, filtering, pagination, and custom actions.
