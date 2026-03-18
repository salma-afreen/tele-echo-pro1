const express = require('express');
const passport = require('passport');
const multer = require('multer');
const path = require('path');
const fs = require('fs');

const app = express();
const upload = multer({ dest: 'uploads/' });

// Middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(passport.initialize());

// Import controllers and modules
const authController = require('./src/auth/authController');
const patientController = require('./src/patients/patientController');
const studyController = require('./src/studies/studyController');
const dicomController = require('./src/dicom/dicomController');
const aiController = require('./src/ai/aiController');
const reportController = require('./src/reports/reportController');

// Authentication Routes
app.post('/api/auth/login', authController.login);
app.post('/api/auth/register', authController.register);
app.post('/api/auth/logout', authController.logout);
app.get('/api/auth/validate', authController.validateToken);

// Patient Routes
app.get('/api/patients', patientController.getAllPatients);
app.post('/api/patients', patientController.createPatient);
app.get('/api/patients/search', patientController.searchPatient);
app.get('/api/patients/:id', patientController.getPatientById);
app.put('/api/patients/:id', patientController.updatePatient);

// Study Routes
app.post('/api/studies', studyController.createStudy);
app.get('/api/studies/:studyId', studyController.getStudy);
app.get('/api/studies', studyController.getAllStudies);
app.put('/api/studies/:studyId', studyController.updateStudy);

// DICOM Upload Routes
app.post('/api/studies/:studyId/upload-dicom', upload.single('dicom'), dicomController.uploadDICOM);
app.get('/api/studies/:studyId/images', dicomController.getStudyImages);
app.get('/api/studies/:studyId/images/:imageId', dicomController.getImageDetails);

// AI Analysis Routes
app.post('/api/studies/:studyId/analyze/views', aiController.analyzeViews);
app.post('/api/studies/:studyId/analyze/measurements', aiController.analyzeMeasurements);
app.post('/api/studies/:studyId/analyze/rwma', aiController.analyzeRWMA);
app.post('/api/studies/:studyId/analyze/valves', aiController.analyzeValves);
app.post('/api/studies/:studyId/analyze/right-heart', aiController.analyzeRightHeart);
app.post('/api/studies/:studyId/analyze/pericardium', aiController.analyzePericardium);
app.get('/api/studies/:studyId/ai-results', aiController.getAIResults);

// Report Routes
app.get('/api/studies/:studyId/report', reportController.getReport);
app.post('/api/studies/:studyId/report/generate', reportController.generateReport);
app.put('/api/studies/:studyId/report', reportController.updateReport);
app.post('/api/studies/:studyId/report/sign', reportController.signReport);
app.post('/api/studies/:studyId/report/export-pdf', reportController.exportPDF);
app.post('/api/studies/:studyId/report/export-pacs', reportController.exportPACS);

// Health Check
app.get('/health', (req, res) => {
  res.json({ status: 'OK', timestamp: new Date() });
});

// Error handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Internal server error', message: err.message });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Teleechocardiography server running on port ${PORT}`);
});

module.exports = app;
